Pitstop is an event-driven system: the services communicate by publishing and handling messages via RabbitMQ. In such a system, messages must not get lost along the way, and receiving a message more than once must not cause any harm. This page describes how Pitstop takes care of that. In short, the services use:

- a **transactional outbox** on the publishing side,
- **dead-lettering** for messages that can't be handled,
- **idempotent consumers** on the receiving side.

Together this gives **at-least-once delivery**: every message arrives, but it can (rarely) arrive more than once.

All the messaging plumbing lives in the *Pitstop.Infrastructure.Messaging* library. See the [README of the library](https://github.com/EdwinVW/pitstop/blob/main/src/Infrastructure.Messaging/README.md) for all the details.

## Transactional outbox
When an API stores data and then publishes an event about it, there are two writes involved: one to the database and one to the message-broker. These can't be done in a single transaction. So if the broker is unavailable right after the database commit, the data is stored but the event is never published. Downstream services (like the Invoice and Notification service) will never hear about it. This is known as the *dual write* problem.

Pitstop solves this with a transactional outbox. The API stores the event in the **same database transaction** as the data. A separate background process (the *outbox dispatcher*) publishes the stored events to RabbitMQ afterwards:

```mermaid
flowchart LR
    R["HTTP request"] -->|"one transaction"| DB[("Data + outbox")]
    R -.->|"wake-up signal<br/>(after commit)"| D["Outbox dispatcher<br/>(BackgroundService)"]
    D -->|"poll pending events, in order"| DB
    D -->|"publish"| MQ["RabbitMQ"]
    D -->|"mark published / delete"| DB
```

- Right after the commit, the request wakes up the dispatcher (`IOutboxSignal.Notify()`), so the event is normally published within milliseconds. The request itself never waits for the broker.
- As a safety net, the dispatcher also polls the outbox every 5 seconds. This picks up events whose signal was missed, for instance after a restart or a broker outage.
- When a publish fails, the dispatcher stops and retries in the next cycle. This keeps the events in the right order.

Each API stores its outbox in its own way:

| Service | Outbox |
|:--|:--|
| WorkshopManagementAPI | The event store *is* the outbox. Every event in the `WorkshopPlanningEvent` table has a `Published` flag that is set once the event is published. |
| CustomerManagementAPI | An `OutboxMessage` table in the same EF Core `DbContext` as the customers. A row is deleted once it is published. |
| VehicleManagementAPI | An `OutboxMessage` table in the same EF Core `DbContext` as the vehicles. A row is deleted once it is published. |

The dispatcher itself (`OutboxDispatcher`) is part of the messaging library. An API only implements the `IOutboxStore` interface and registers it:

```csharp
builder.Services.UseRabbitMQMessagePublisher(builder.Configuration);
builder.Services.AddOutbox(sp => new EfOutboxStore(sp.GetRequiredService<CustomerManagementDBContext>()));
```

> The outbox stores of the Customer and Vehicle API store each event as JSON. The dispatcher reads it back as a `JsonNode` (System.Text.Json DOM) and publishes it as-is, so the published message is byte-for-byte the JSON that was stored. See [Message serialization](#message-serialization) below.

You can see the outbox at work by stopping the RabbitMQ container and registering a customer in the web-app. The registration succeeds. Once you start RabbitMQ again, the `CustomerRegistered` event is published within a couple of seconds.

## Dead-lettering
A message handler can fail to handle a message. For example because the database is down, or because the message contains invalid data (a so called *poison message*). Such a message must not be lost, but it must also not block the queue.

The message handler in the messaging library therefore does the following:

- When the handling succeeds, the message is acknowledged (acked) and removed from the queue.
- When the handling fails (the handler returns `false` or throws an exception), or the message has no `MessageType` header, the message is rejected (nacked) without requeueing it. RabbitMQ then moves it to a dead-letter queue.

For every queue, the library declares a dead-letter exchange `<queue>.dlx` and a dead-letter queue `<queue>.dlq`. So for the queue of the Invoice service (`Invoicing`) you will find the queue `Invoicing.dlq` in the RabbitMQ management dashboard.

Messages in a dead-letter queue stay there until someone takes a look at them. There is no automatic retry. Once the cause is fixed, you can move the messages back to the original queue using the *Move messages* option in the RabbitMQ management dashboard (this requires the shovel plugin).

> The handler also uses a *prefetch count* (setting `PrefetchCount` in the `RabbitMQHandler` config section, default 10). This limits the number of unacknowledged messages RabbitMQ pushes to a service at once.

## Idempotent consumers
At-least-once delivery means a consumer can receive the same message twice. For instance when a service crashes after publishing an event but before marking it as published, or when 2 instances of the same API share one database (like CustomerManagementAPI v1 and v2 in the [service-mesh](Run%20the%20application%20with%20a%20Service%20Mesh) demo). Also, replaying a message from a dead-letter queue is only safe when handling it a second time does no harm.

That's why all consumers in Pitstop are idempotent:

- The **WorkshopManagementEventHandler** ignores a customer, vehicle or maintenance-job it has already stored.
- The **Invoice service** and **Notification service** only insert data that doesn't exist yet.
- The **Invoice service** first stores an invoice and marks its maintenance-jobs as invoiced (in one transaction), and then sends the invoice email. An invoice that could not be sent is resent on the next *DayHasPassed* event.
- The **WorkshopManagementAPI** rejects a maintenance-job with an id that already exists in the planning.

> The Invoice service has one known edge case: when it crashes after sending an invoice email, but before marking the invoice as sent, the invoice is sent twice. For Presto Print that's a matter of throwing away one printed invoice.

## Message serialization
Messages are serialized to JSON with **System.Text.Json**, using the `MessageSerializer` class of the messaging library. All publishers and consumers use this class, so they always agree on the format:

- Property names are **PascalCase** and are read case-insensitively.
- Enums are written as **camelCase text**.
- Dates are ISO 8601 (`DateTime` and `DateOnly`).

A consumer deserializes the message body to a `JsonNode` first, reads the message id for logging and then converts it to the message type it handles:

```csharp
JsonNode messageNode = MessageSerializer.Deserialize(message);
string messageId = MessageSerializer.GetMessageId(messageNode);
var customerRegistered = MessageSerializer.Deserialize<CustomerRegistered>(messageNode);
```

The messages (commands and events) are classes with `public readonly` fields that are set through a single constructor. System.Text.Json ignores fields by default, so every serializer in Pitstop (messaging, event store, APIs and the web-app's Refit clients) sets `IncludeFields = true`. Without it, a message is serialized as `{}`.

> The customer and vehicle info in the *PlanMaintenanceJob* command and the *MaintenanceJobPlanned* event are value tuples. Their element names don't exist at runtime, so in the JSON they show up as `Item1`, `Item2` and `Item3`.

The *WorkshopManagementAPI* uses the same conventions for its event store (indented JSON).

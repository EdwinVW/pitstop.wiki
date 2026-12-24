I've created a solution architecture diagram which shows all the moving parts in the application. You will probably recognize how the different bounded-contexts in the context-map are represented by the services in this architecture:

[![Solution Architecture](img/solution-architecture.png)](img/solution-architecture.png)

*(Click the image to zoom)*

## PitStop Web App
The web application is the front-end for the system. Users can manage customers, vehicles and the planning for the workshop from this front-end. The front-end will only communicate with the different APIs in the system and has no knowledge of the message-broker or any other services.

The web-app retries failed GET requests to the APIs (3 times, with exponential backoff). A POST is never retried, because the API could have handled the request even though the response got lost. Retrying it could register a customer, vehicle or maintenance-job twice. When an API is unavailable, the web-app shows an *offline* page. When an API rejects a request (e.g. because of a business-rule violation), the reason is shown in the form.

> The WebApp does reference the *Pitstop.Infrastructure.Messaging* package, but only to reuse its command and event base-types for the messages it sends to the APIs. It contains no RabbitMQ code.

## Customer Management Service
This service offers an API that is used to manage Customers in the system. For now, only CREATE and READ functionality (list and single by unique Id) is implemented. 

This service handles the following commands:

- RegisterCustomer

This service publishes the following events:

- CustomerRegistered

The event is stored in an outbox table in the same transaction as the customer, and published by a background dispatcher (see [Reliable messaging](Reliable%20messaging)).

> The customer data can include a loyalty-level. This is a feature that is switched off by default (setting `Features:LoyaltyLevel`). It is used to demonstrate canary releasing a "v2" of the service when [running with a service-mesh](Run%20the%20application%20with%20a%20Service%20Mesh).

## Vehicle Management Service
This service offers an API that is used to manage Vehicles in the system. For now, only CREATE and READ functionality (list and single by unique Id) is implemented. 

This service handles the following commands:

- RegisterVehicle

This service publishes the following events:

- VehicleRegistered

Just like the Customer Management Service, this service uses an outbox table for publishing its events.

## Workshop Management Service
This service contains 2 parts: an API for managing the workshop planning and an event-handler that handles events and builds a read-model that is used by the API. 

### API
This is an API that is used to manage Maintenance Jobs in the system. Because we want to be able to keep Workshop Management up and running even when other services are down, the API also offers functionality to retrieve vehicle and customer information from the read-model. This read-model is filled by the event-handler (described below). 

This service handles the following commands:

- PlanMaintenanceJob
- FinishMaintenanceJob

This service publishes the following events:

- WorkshopPlanningCreated
- MaintenanceJobPlanned
- MaintenanceJobFinished

Within this bounded-context I've used a DDD approach. The Workshop Planning aggregate handles all commands and yields events that will then be published using the message-broker. The aggregate guards several business rules. For instance: a maintenance-job must start on the date of the planning, its id must be unique within the planning, a vehicle can't be serviced by 2 maintenance-jobs at the same time and at most 3 maintenance-jobs can run in parallel (there are only 3 workstations in the garage). When a command violates one of these rules, the API returns a *409 Conflict*.

Because this aggregate uses event-sourcing for persisting its state, every command that comes in is first transformed into an event that is handled by the aggregate. This will actually change the internal state of the aggregate. The state is persisted by storing the list of all events that occurred for 1 aggregate instance. When another command comes in for an aggregate instance (identified by its unique Id), all events are replayed and handled by the aggregate to return it to its former state. The aggregate offers a specific constructor that takes a list of events and replays them internally.

The event store also serves as the outbox for publishing the events: every event has a `Published` flag. A background dispatcher publishes the unpublished events in order and then sets the flag (see [Reliable messaging](Reliable%20messaging)). So the API never publishes directly to the message-broker.

### Event-handler
The event-handler ingests events containing information about Customers and Vehicles coming from the message-broker. It only handles events from the message-broker and offers no API. As stated above, it builds a read-model that is used by the front-end when scheduling maintenance jobs. This ensures that we can always schedule new maintenance jobs and manage existing jobs even though the Customer Service or Vehicle Service is offline.

Because the read-model is filled asynchronously, a vehicle that has just been registered can take a moment to show up when scheduling a maintenance job. That's eventual consistency for you.

This service handles the following events:

- CustomerRegistered
- VehicleRegistered
- MaintenanceJobPlanned
- MaintenanceJobFinished

## Notification Service
The notification service sends a notification to every customer that has a maintenance job planned on the current day. It uses the date in the *DayHasPassed* event as "the current day". It only handles events from the message-broker and offers no API. 

This service handles the following events:

- CustomerRegistered
- DayHasPassed
- MaintenanceJobPlanned
- MaintenanceJobFinished

## Invoice Service
The invoice service creates an invoice for all maintenance jobs that have been finished (and are not yet invoiced). It only handles events from the message-broker and offers no API. The invoice is created as an HTML email message which is emailed to PrestoPrint, a fictitious printing company.

An invoice is first stored (and its maintenance jobs are marked as invoiced) and only then emailed. When sending the email fails, the invoice is resent on the next *DayHasPassed* event. So a failing mail server never results in a second invoice for the same maintenance jobs.

This service handles the following events:

- CustomerRegistered
- DayHasPassed
- MaintenanceJobPlanned
- MaintenanceJobFinished

## Time Service
The Time service is a service that informs other services when a certain time-period has passed. For now only the *DayHasPassed* event is supported. It is published right after local midnight and contains the date of the day that just started.

I chose this approach to make testing of time-related functionality simple without the need for messing with the system-clock on test-machines. So instead of acting upon time-outs based on the system-time, services act upon events.

This service publishes the following events:

- DayHasPassed

## Auditlog Service
The AuditLog service picks up all events from the message-broker and stores them in a log file per day for later reference (in the folder `/var/log/pitstop/auditlog`, which is mounted on a volume). Only the type and id of each message are sent to the central logging, so no personal customer data ends up there. It only handles events from the message-broker and offers no API.

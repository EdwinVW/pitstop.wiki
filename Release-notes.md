This page describes the notable changes in Pitstop, and what you need to do when you upgrade an existing (local) installation.

## Version 2.0.0 (December 2026)
This release is a thorough clean-up of the whole solution. A code analysis surfaced a number of bugs (mostly around reliability: messages that could get lost, invoices that could be sent twice, retries that created duplicate data) and a list of improvements. All of these have been addressed. The functionality of the application is the same, but it got a lot more robust along the way.

The version number is shown on the *Home* and *About* pages of the web-app.

### Messaging
- Messages are published using a **transactional outbox**. An API stores its events in the same transaction as its data, and a background dispatcher publishes them. A RabbitMQ outage no longer blocks HTTP requests or loses events. See [Reliable messaging](Reliable%20messaging).
- Messages that can't be handled are **dead-lettered** instead of silently lost. Every queue gets a `<queue>.dlx` exchange and a `<queue>.dlq` queue.
- All consumers are **idempotent**, so a message that arrives twice does no harm.
- The *Pitstop.Infrastructure.Messaging* package is version **8.0.0**. It contains the dead-lettering, the outbox and a prefetch setting. The publisher and handler are registered as singletons (one connection per service instead of one per request).
- All JSON serialization uses **System.Text.Json** instead of Newtonsoft.Json: the messages on the bus, the outbox, the event store, the APIs and the web-app's Refit clients. Messages keep their PascalCase JSON (enums as camelCase text). `MessageSerializer.Deserialize` now returns a `JsonNode` instead of a `JObject` (a breaking change, hence version 8.0.0 of the package). Consumers deserialize with `MessageSerializer.Deserialize<T>(node)` and read the message id with `MessageSerializer.GetMessageId(node)`.
- The *DayHasPassed* event contains the date of the day that just started (field `Date`). The Time service publishes it at the first check after local midnight (instead of 24 hours after it started).

### Services
- **Invoice service:** an invoice is stored first and sent afterwards. An invoice that could not be sent is resent on the next *DayHasPassed* event. Invoice ids use a 24-hour clock plus a random part, amounts above € 999.99 no longer overflow, and the invoice email is valid (and HTML-encoded) HTML.
- **Invoice and Notification service:** a missing customer no longer stops the whole daily batch. The customer is skipped and logged, and the next one is handled. Sending email via SMTP uses the configured credentials and retries correctly.
- **WorkshopManagementEventHandler:** one database error no longer stops the handling of all subsequent events (it uses a `DbContext` per message).
- **Auditlog service:** Seq only gets the message type and id (no personal data). The audit log files are stored on a volume, so they survive a recreated container.
- **APIs:** errors are returned as `ProblemDetails` with the correct HTTP status codes: 400 for invalid input, 404 for unknown items and 409 for business-rule violations, duplicates and concurrency conflicts. The Customer and Vehicle APIs validate their input.
- **APIs:** requests and responses are serialized with System.Text.Json (ASP.NET Core web defaults: camelCase, case-insensitive reads). Enums in responses stay numeric, except the `status` of a maintenance-job, which is text.
- **WorkshopManagement domain:** 2 new business rules. A maintenance-job must start on the date of the planning, and a maintenance-job id must be unique within the planning. License numbers are stored in upper case.
- All databases are created or migrated once at startup, instead of on every request. The event store timestamps are stored in UTC.

### Web-app
- Only GET requests are retried (3 times, with exponential backoff). A POST is sent exactly once, so a retry can never register a customer, vehicle or maintenance-job twice.
- The *offline* page is only shown when an API is really unavailable. Other errors (like a validation error from an API) are shown in the form.
- The front-end uses **Bootstrap 5** and **jQuery 3.7**, installed with **pnpm** and bundled with **Vite**. There are no CDN references anymore.
- Antiforgery (CSRF) tokens are validated on every POST.

### Docker, Kubernetes and tooling
- `docker compose` waits until RabbitMQ and SQL Server are healthy before starting the services.
- The infrastructure images are pinned: `rabbitmq:4.2-management-alpine`, `mssql/server:2022-CU18-ubuntu-22.04`, `datalust/seq:2025.2` and `maildev/maildev:2.2.1`. MailDev 2 listens on port 1025 for SMTP inside the containers. On the host, the ports stay the same (25 and 4000).
- The ASP.NET base image contains `curl`, so the `HEALTHCHECK` of the APIs and the web-app actually works.
- The CustomerManagementAPI v2 used in the service-mesh demos is no longer a separate image. It is the same `1.0` image with the feature flag `Features:LoyaltyLevel` switched on.
- Unit-test projects were added for every service, the messaging library and the web-app. The UI test polls for the read-model instead of waiting a fixed amount of time.
- All credentials are clearly marked as demo-only (see the root README of the repo).

### Upgrading an existing installation
If you already ran a previous version of Pitstop on your machine, take these steps once:

1. Rebuild all the Docker images using the `RebuildAllDockerImages` script (the base images have changed). See [Building the Docker images](Building%20the%20Docker%20images).
2. Stop the application and delete the complete `src/.containerdata` folder (SQL Server, RabbitMQ and audit log data). Existing data is not migrated, you start with an empty system:
   - RabbitMQ 4 can't start on data written by RabbitMQ 3. And the existing queues must be recreated anyway, because they now have a dead-letter exchange (RabbitMQ refuses to redeclare an existing queue with different arguments). Messages that are still in the queues are lost.
   - The event store, the outbox tables and the audit log contain JSON written by Newtonsoft.Json. Pitstop 2.0 only reads and writes JSON with System.Text.Json and doesn't convert the existing data.
3. Start the application. The databases are created automatically at startup.
4. When you run on Kubernetes: delete the `auditlog-pvc` persistent volume claim (or the complete `pitstop` namespace) before you deploy the new version, for the same reason.
5. When you use the Kubernetes service-mesh demo: there is no `pitstop/customermanagementapi:2.0` image anymore. The v2 manifests use the `1.0` image with an environment variable.

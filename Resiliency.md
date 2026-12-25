In places where the services access external resources (e.g. RabbitMQ, PostgreSQL or the mail-server), I have added retry logic to cope with stuff not being up & running when accessing it. This retry logic is implemented using [Polly](https://github.com/App-vNext/Polly) resilience pipelines.

## Startup
When the solution starts, Docker Compose first waits until RabbitMQ and PostgreSQL report *healthy* (see [Health monitoring](Health%20monitoring)) before it starts the services. Every service initializes (or migrates) its database once at startup, before it starts handling requests or messages.

You could still see a couple of *Error connecting to RabbitMQ (attempt 1 of 10). Retrying in 5 sec.* and *Error connecting to DB. Retrying in 10 sec.* messages in the logging. This is expected and not a problem. This is Polly doing its work to make sure that failures that occur when calling a component that is still starting up are handled gracefully.

Sometimes though when you run the application for the first time, starting and initializing PostgreSQL takes a lot longer (for instance on a slow machine, or on Kubernetes where there is no `depends_on`). So you could run into the situation that starting and initializing PostgreSQL takes longer than the configured retries. In that case, the service will not start and logs an error. Just restart the containers that stopped (or stop and restart all of them).

## Runtime
Once the application is running, the following mechanisms keep it going when something fails:

| Where | What happens |
|:--|:--|
| Web-app → APIs | Failed GET requests (network errors, time-outs, HTTP 408 and 5xx) are retried 3 times with exponential backoff. POST requests are never retried, to prevent duplicates. When an API stays unavailable, the web-app shows an *offline* page for that part of the application. |
| APIs → RabbitMQ | The APIs don't publish events directly. Events are stored in an outbox and published by a background dispatcher. When RabbitMQ is down, HTTP requests still succeed and the events are published once RabbitMQ is back. See [Reliable messaging](Reliable%20messaging). |
| Services → their database | When handling a message fails (e.g. because the database is down), the message is moved to a dead-letter queue instead of being lost. See [Reliable messaging](Reliable%20messaging). |
| Invoice / Notification service → mail-server | Sending an email is retried 3 times (with 2 seconds in between). An invoice that still can't be sent is resent on the next *DayHasPassed* event. |
| Time service → RabbitMQ | When publishing the *DayHasPassed* event fails, it is retried at the next check (every minute). |

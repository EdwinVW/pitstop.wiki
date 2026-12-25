This describes the technology and libraries used to build this application. I'm not going to describe in detail how the different components work. For that I refer you to the documentation of each component on the Internet.

**.NET & ASP.NET Core**  
The application is built completely using .NET and ASP.NET Core. See [https://dot.net](https://dot.net ".NET web-site") for more info.

**Entity Framework Core**  
For the *CustomerManagementAPI*, the *VehicleManagementAPI* and the *WorkshopManagementEventHandler* database-access is implemented using Entity Framework Core code-first, with the PostgreSQL provider *Npgsql.EntityFrameworkCore.PostgreSQL*. The unit-tests of these projects use EF Core with an in-memory SQLite database (*Microsoft.EntityFrameworkCore.Sqlite*). See [https://docs.microsoft.com/en-us/ef/core/index](https://docs.microsoft.com/en-us/ef/core/index "EF Core docs") for more info.

**Docker**  
Every service within the system and all infrastructural components (database, message-broker, mail-server) are run in a Docker container. In this solution, only Linux based containers are used. Docker Compose is used to compose the application and connect all the components. See [https://www.docker.com/](https://www.docker.com/ "Docker web-site") for more info.

**Kubernetes**  
Kubernetes is an alternative to Docker-Compose. It is a container orchestrator that can be used to deploy the containers on a (multi-machine) cluster and manage the entire solution. See [https://kubernetes.io/](https://kubernetes.io/ "Kubernetes web-site") for more info.

**Istio**  
Istio is used to build a service-mesh for the entire Pitstop application. It is an add-on for Kubernetes to handle all kinds of deployment scenario's (canary releasing, A/B testing, zero downtime deployments, etcetera) See [https://istio.io/](https://istio.io/ "Istio web-site") for more info.

**RabbitMQ**  
RabbitMQ is used as message-broker. I use a default RabbitMQ Docker image (including management) from Docker Hub. All the RabbitMQ code is wrapped in the *Pitstop.Infrastructure.Messaging* library (published on NuGet). See [Reliable messaging](Reliable%20messaging) for how it handles failures. See [https://www.rabbitmq.com/](https://www.rabbitmq.com/ "RabbitMQ web-site") for more info.

**PostgreSQL**  
The database server used to host all databases is PostgreSQL. In this sample application, I chose to use a single PostgreSQL server for hosting all databases (one database per service). In a production environment you could choose for a setup with multiple servers to enable fail-over scenarios in case of an emergency. I use the official `postgres` Docker image from Docker Hub. This image is available for both x64 and arm64, so Pitstop runs natively on Apple Silicon Macs too (SQL Server, which Pitstop used before, has no arm64 image). See [https://www.postgresql.org/](https://www.postgresql.org/ "PostgreSQL web-site") for more info.

**Npgsql**  
Npgsql is the ADO.NET data provider for PostgreSQL. It is used by Dapper (see below), by the health-checks of the WorkshopManagementAPI (*AspNetCore.HealthChecks.NpgSql*) and by the UITest for clearing the databases. The Entity Framework Core provider for PostgreSQL is built on top of it. See [https://www.npgsql.org/](https://www.npgsql.org/ "Npgsql web-site") for more info.

**MailDev**  
To simulate sending emails, I use MailDev. This test-server acts as both an SMTP Server as a POP3 server and offers a website to see the mails that were sent. No emails are actually sent when using this test-server. I use the default MailDev Docker image from Docker Hub. Inside the containers, MailDev listens on port 1025 (SMTP) and 1080 (web-UI). These are mapped to port 25 and 4000 on the host. See [https://github.com/maildev/maildev](https://github.com/maildev/maildev "MailDev Github repo") for more info.

**Serilog**  
Serilog an open-source logging framework for .NET (Core). It supports semantic/structured logging. All components within the solution use Serilog for logging information and errors. Log information is sent to the Console and to a Seq server (described below). See [https://serilog.net/](https://serilog.net/) for more info.

**Seq**  
Seq is a central log server that can aggregate logging from several different logging-frameworks (including Serilog). It supports structured logging and offers rich searching and filtering capabilities. All logging within the PitStop solution is sent to Seq. I use the Seq Docker image from Docker Hub. See [https://getseq.net/](https://getseq.net/) for more info.

**Polly**  
Polly is used to make sure the services are resilient to outages of other services. It offers automatic retry, time-out and circuit-breaker logic that is used at every interaction with resources that could be down (database, message-broker, mail-server, other services). All code uses Polly resilience pipelines (`ResiliencePipeline` with `ExecuteAsync`). In the web application, it is used in a `DelegatingHandler` that retries failed GET requests to the Web APIs (POST requests are never retried). See [Resiliency](Resiliency) for more info. See [https://github.com/App-vNext/Polly](https://github.com/App-vNext/Polly "Polly Github repo") for more info.

**System.Text.Json**  
All JSON serialization uses System.Text.Json, which is part of .NET (no extra package): the messages on the message-broker, the outbox, the event store, the Web APIs and the Refit clients of the web application. Because the messages are classes with `public readonly` fields, every serializer sets `IncludeFields = true`. See [Reliable messaging](Reliable%20messaging#message-serialization) for the message format. See [https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/overview](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/overview "System.Text.Json docs") for more info.

**Refit**  
Refit is used to simplify calling REST APIs. The web application only defines an interface per API; the HTTP clients are generated and registered using *Refit.HttpClientFactory*. The request and response bodies are serialized using Refit's System.Text.Json serializer (`SystemTextJsonContentSerializer`). See [https://github.com/paulcbetts/refit](https://github.com/paulcbetts/refit "Refit Github repo") for more info. 

**SwashBuckle**  
Swashbuckle is used for auto-generating Swagger documentation and a test-ui for the ASP.NET Web APIs. See [https://github.com/domaindrivendev/Swashbuckle](https://github.com/domaindrivendev/Swashbuckle "Swashbuckle Github repo") for more info.

**Dapper**  
Dapper is used as lightweight ORM layer (on top of Npgsql) in the *WorkshopManagementAPI*, the *InvoiceService* and the *NotificationService*. The SQL in these services is written for PostgreSQL (for example `insert ... on conflict do nothing` for idempotent inserts). See [https://github.com/StackExchange/Dapper](https://github.com/StackExchange/Dapper "Dapper Github repo") for more info.

**MSTest**  
MSTest is the Microsoft unit-testing framework. It is used in all the unit-test projects (see [Automated tests](Automated%20tests)) and the UITest project.

**Moq**  
Moq is a mocking framework. It is used in the unit-test projects. See [https://github.com/Moq/moq4/wiki/Quickstart](https://github.com/Moq/moq4/wiki/Quickstart) for more info.

**Playwright**  
Playwright is a UI testing framework for driving a browser or application in an automated test. It is used in the UITest project. See the [Playwright website](https://playwright.dev/dotnet/) for more info.

**Bootstrap & jQuery**  
The web application uses [Bootstrap](https://getbootstrap.com/) for its layout and styling. [jQuery](https://jquery.com/) is only used for client-side form validation (*jquery-validation* and *jquery-validation-unobtrusive*).

**pnpm & Vite**  
The front-end libraries of the web application are installed using the [pnpm](https://pnpm.io/) package manager and bundled and minified using [Vite](https://vite.dev/). No CDN is used: all assets are served by the web application itself. See the [README of the WebApp](https://github.com/EdwinVW/pitstop/blob/main/src/WebApp/README.md) for the available commands.

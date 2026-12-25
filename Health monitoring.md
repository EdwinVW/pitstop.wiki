Every API service and the web-application are equipped with a health-monitoring end-point. You can check the health of the service by doing an HTTP request to the health-check URL (`/hc`):

![](img/health-check-browser.png) 

The health-checks are implemented using the health-checks middleware that is built into ASP.NET Core (`AddHealthChecks()` and `UseHealthChecks("/hc")`). See [the docs](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks) for more info. The APIs that use Entity Framework Core (CustomerManagementAPI and VehicleManagementAPI) also check whether they can connect to their database (`AddDbContextCheck`). The WorkshopManagementAPI checks both its databases (the event store and the read-model) using `AddNpgSql` from the *AspNetCore.HealthChecks.NpgSql* package.

In the `Dockerfile` of the services, a `HEALTHCHECK` statement is added. This check will periodically (every 30 seconds) check the health of the service by calling the health-check URL of the service:

```
HEALTHCHECK --interval=30s --timeout=3s --retries=1 CMD curl --silent --fail http://localhost:5100/hc || exit 1
```

The ASP.NET runtime base image doesn't contain `curl`. That's why the Pitstop ASP.NET base image (`dotnet-aspnet-base-dockerfile`, see [Building the Docker images](Building%20the%20Docker%20images)) installs it. You can check the health status of a running container using: `docker inspect --format '{{.State.Health.Status}}' <container>`.

**Infrastructure health-checks**  
In the `docker-compose.yml` file, RabbitMQ and PostgreSQL also have a health-check (`rabbitmq-diagnostics ping` and `pg_isready -U postgres -h localhost`). The services that depend on them use `depends_on` with `condition: service_healthy`, so they are only started once RabbitMQ and PostgreSQL are ready to accept connections. The web-app doesn't wait for the APIs to become healthy (it would take at least 30 seconds), because it can cope with an API that is not available yet (see [Resiliency](Resiliency)).

> The PostgreSQL health-check connects over TCP (`-h localhost`) on purpose. The first time the container starts, the image initializes the database server using a temporary server that only listens on a Unix socket. Checking over TCP makes sure the container only reports *healthy* once the real server accepts connections.

On Kubernetes, the PostgreSQL deployment uses the same `pg_isready` command as readiness probe.

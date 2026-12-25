The first time the services are started, the necessary databases are automatically created. Pitstop uses a single PostgreSQL server that hosts one database per service:

| Database | Used by |
|:-|:-|
| CustomerManagement | CustomerManagementAPI |
| VehicleManagement | VehicleManagementAPI |
| WorkshopManagementEventStore | WorkshopManagementAPI (event store) |
| WorkshopManagement | WorkshopManagementAPI and WorkshopManagementEventHandler (read-model) |
| Invoicing | InvoiceService |
| Notification | NotificationService |

## Inspecting the databases
You can check whether the databases were created by connecting to the PostgreSQL server. Use `localhost` as host and port `5433` (`30000` when running in Kubernetes). The user is `postgres`, the (demo) password is in the `docker-compose.yml` file. 

> PostgreSQL listens on port `5433` on the host instead of the default port `5432`, so a PostgreSQL server that is installed locally on your machine doesn't get in the way.

The easiest way is to use `psql` (the PostgreSQL command-line client) that is available in the container. Nothing needs to be installed on your machine:

```
docker exec -it postgres psql -U postgres
```

Type `\l` to list the databases. You should see something like this:

```
                List of databases
             Name             |  Owner   | ...
------------------------------+----------+-----
 CustomerManagement           | postgres | ...
 Invoicing                    | postgres | ...
 Notification                 | postgres | ...
 postgres                     | postgres | ...
 template0                    | postgres | ...
 template1                    | postgres | ...
 VehicleManagement            | postgres | ...
 WorkshopManagement           | postgres | ...
 WorkshopManagementEventStore | postgres | ...
```

To look at the tables and data of a specific database, connect to that database directly and use `\dt` to list its tables (`\q` quits `psql`):

```
docker exec -it postgres psql -U postgres -d CustomerManagement
```

```sql
select * from Customer;
```

You can also use a graphical client, like the [PostgreSQL extension for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-ossdata.vscode-pgsql).

> All tables and columns have **lowercase** names (e.g. `customer` and `licensenumber`). PostgreSQL converts unquoted names to lowercase, so `select * from Customer` works fine. Don't put quotes around a name: `"Customer"` refers to a (non-existing) table with an uppercase *C*. 

## How it works
Every service creates its database once, at startup. This includes the event-store database *WorkshopManagementEventStore* that is used by the *WorkshopManagementAPI*. The CustomerManagementAPI, VehicleManagementAPI and WorkshopManagementEventHandler use Entity Framework Core migrations for this. The services that use Dapper (WorkshopManagementAPI, InvoiceService and NotificationService) create their database and tables with idempotent statements (`CREATE TABLE IF NOT EXISTS`). So you can safely restart the services as often as you like.

Next to the tables with the data of the services, you will also find some tables that are used for publishing events reliably: the `outboxmessage` tables in the *CustomerManagement* and *VehicleManagement* databases. See [Reliable messaging](Reliable%20messaging) for more info.

> Existing SQL Server data from an older version of Pitstop is not migrated to PostgreSQL. Delete the `src/.containerdata/sqlserver` folder once: it is no longer used. The services create empty PostgreSQL databases at startup.

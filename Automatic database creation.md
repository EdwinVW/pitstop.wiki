The first time the services are started, the necessary databases are automatically created. You could check this by connecting to the SQL Server using SSMS and looking at the different databases.

Use `localhost` as host and port `1434` (`30000` when running in Kubernetes). Separate the server and port with a comma in the connection string (`localhost,1434`). 

You should see something like this:

![](img/ssms-databases.png)

Every service creates (or migrates) its database once, at startup. This includes the event-store database *WorkshopManagementEventStore* that is used by the *WorkshopManagementAPI*. The CustomerManagementAPI and VehicleManagementAPI use Entity Framework Core migrations for this.

When you start a new version of Pitstop on existing databases, the schema is upgraded automatically at startup as well (for instance by adding a column or converting a column to another data-type). These upgrades only change something when it's needed, so you can safely restart the services as often as you like.

Next to the tables with the data of the services, you will also find some tables that are used for publishing events reliably: the `OutboxMessage` tables in the *CustomerManagement* and *VehicleManagement* databases. See [Reliable messaging](Reliable%20messaging) for more info.

The first time the services are started, the necessary databases are automatically created. You could check this by connecting to the SQL Server using SSMS (server *localhost*, port 1434; separate the server and port with a comma in SSMS: `localhost,1434`) and looking at the different databases:

![](img/ssms-databases.png)

Upon the registration of the first Maintenance Job, the event-store database *WorkshopManagementEventStore* will be created automatically.
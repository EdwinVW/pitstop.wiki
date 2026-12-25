The Pitstop solution contains 2 types of tests: unit-tests and UI tests. 

**Unit-tests**  
Every service, the messaging library and the web-app have their own unit-test project:

| Project | What is tested |
|:--|:--|
| *AuditlogService.UnitTests* | Writing the audit log (file per day, no personal data in the logging). |
| *CustomerManagementAPI.UnitTests* | The controller (validation, status codes, duplicates), the outbox store and the loyalty-level feature flag. |
| *Infrastructure.Messaging.UnitTests* | Reading the configuration, acking / dead-lettering messages and the outbox dispatcher. |
| *InvoiceService.UnitTests* | Creating and (re)sending invoices, and the SMTP retry logic. |
| *NotificationService.UnitTests* | Sending notifications, and the SMTP retry logic. |
| *TimeService.UnitTests* | Publishing the *DayHasPassed* event at the date boundary. |
| *VehicleManagementAPI.UnitTests* | The controller (validation, status codes, duplicates) and the outbox store. |
| *WebApp.UnitTests* | The controllers, the retry handler for the API calls and the handling of API errors. |
| *WorkshopManagement.UnitTests* | The WorkshopManagement domain (core domain), the command handlers, the API controller, the exception handling and the event store type registry. |
| *WorkshopManagementEventHandler.UnitTests* | Building the read-model, including handling duplicate events. |

You can run all the unit-tests at once by executing the following steps:

- Open a command-prompt.
- Change the current-folder to the *src* folder within the repo.
- Execute the following command: `dotnet test pitstop.sln`.

You can also run the tests of a single project by executing `dotnet test` in the *src/[Project].UnitTests* folder.

> The unit-tests use test-data builders to generate random data for the tests. These builders use generic random value generators in the TestUtils project. This project also contains a `FakeTimeProvider` that is used for testing time-related logic without waiting for the clock.

> The tests that need a database use Entity Framework Core with an in-memory SQLite database. For every `DbContext` there are also model tests that check the PostgreSQL specific mapping (lowercase table and column names, and the `timestamp` / `timestamptz` column types of the date/time properties). The hand-written PostgreSQL SQL (like the event store and the Dapper repositories) and the EF Core migrations are not covered by the unit-tests: there are no tests against a real PostgreSQL server. That is covered by the UI test, which runs against the complete application.

> Running `dotnet test pitstop.sln` also runs the UI test. That test fails when the application is not running (see below). To run only the unit-tests, exclude the UI test using a filter:
>
> ```
> dotnet test pitstop.sln --filter "FullyQualifiedName!~UITest"
> ```
>
> This skips every test whose fully qualified name contains `UITest` (the UI test lives in the `Pitstop.UITest` namespace). For the UITest project, `dotnet test` reports *No test matches the given testcase filter*. That's expected: it means the filter did its job.

**UI Tests**  
The UI tests are situated in the *UITest* project. This project contains a single end-to-end scenario test (`Full_MaintenanceJob_Process`) that walks through the UI: it registers a customer, a vehicle and a maintenance-job (including cancelling and restarting each registration form), finishes the maintenance-job and verifies that its status changes from *Planned* to *Completed*. Along the way it uses the menu-buttons of the UI to navigate between the screens. It does this by automating the browser using [Playwright](https://playwright.dev/dotnet/). These tests are mainly used for integration-/regression-testing. 

Because Pitstop is eventually consistent, a newly registered vehicle shows up on the *schedule maintenance* page only after the *WorkshopManagementEventHandler* has handled the *VehicleRegistered* event. The test doesn't wait a fixed amount of time for this, but reloads the page until the vehicle is available (with a time-out of 30 seconds).


> ⚠️ CAUTION!  
> The UITest clears all data from the databases before it starts (it truncates the tables of every database, including the outbox tables). This is to make sure there is a consistent starting point for the test. It connects to PostgreSQL on `localhost:5433` (Docker Compose) or `localhost:30000` (Kubernetes) and uses the first one that answers. If you have data in the databases you want to keep, backup this before running the UITests.


You can run the tests by executing the following steps:

- Start the application as described above.
- Open a command-prompt.
- Change the current-folder to the *src/UITest* folder within the repo.
- Execute the following command: `dotnet test`.

A browser-window will be opened and automated by Playwright. By default, the MS Edge browser is used. But you can change this by changing the *Channel* property of the *BrowserTypeLaunchOptions* used in the file [*PitstopApp.cs*](https://github.com/EdwinVW/pitstop/blob/main/src/UITest/PageModel/PitstopApp.cs#L60). See the [Playwright documentation](https://playwright.dev/dotnet/docs/api/class-browsertype#browser-type-launch-option-channel) for the supported values. When integrating this into a CI pipeline, you can also use the headless mode supported by Playwright (also a *BrowserTypeLaunchOptions* property).


In order to test the application, make sure the application is running.

To test the application you need to open the following web-pages:

> Use different ports (described below) when running on Kubernetes.

- The RabbitMQ management dashboard: [http://localhost:15672](http://localhost:15672).   
- The MailDev inbox: [http://localhost:4000](http://localhost:4000).
- The PitStop web-application: [http://localhost:7005](http://localhost:7005).
- The Seq logging console: [http://localhost:5341](http://localhost:5341).

When running on Kubernetes, the infrastructure services run on different ports, you have to use the following URLs:

- The RabbitMQ management dashboard: [http://localhost:30001](http://localhost:30001).   
- The MailDev inbox: [http://localhost:30002](http://localhost:30002).
- The Seq logging console: [http://localhost:30003](http://localhost:30003).

To log into the RabbitMQ dashboard, use the following credentials:  
- Username: `rabbitmquser` 
- Password: `DEBmbwkSrzy9D1T9cJfa`  

> These are demo credentials. Don't reuse them outside a local demo environment.

Now you can follow the following scenario (make sure you fill all the fields in the entry-forms):

- Register a new customer on the *Customer Management* screen.
- Register a new Vehicle for this customer on the *Vehicle Management* screen.
- Register a couple of Maintenance Jobs for the vehicle on the *Workshop Management* screen.

Now you've used the basic functionality of the application. We'll test the functionality of the *Notification service* next. 

## Testing notifications
To test the *Notification Service*, make sure you have scheduled a Maintenance Job for today. The *Notification service* reacts to the *DayHasPassed* event that is normally published by the *Time service*. But in stead of waiting until midnight, we'll publish such an event using the RabbitMQ Management Dashboard. Open the browser window (or tab) that shows the RabbitMQ Management Dashboard. Go to the *Exchanges* tab and click the *Pitstop* exchange. Now expand the *Publish message* part of the screen. To send the correct event, we need to add a header to the message. You do this by adding a header named *MessageType* and value *DayHasPassed*. The body (payload) of the message should contain an empty object (defined in JSON):

![](img/day-has-passed-event.png)

> The *DayHasPassed* event published by the *Time service* contains the date of the day that just started (e.g. `{ "Date": "2026-12-24" }`). The *Notification service* uses this date to determine "today". When the message contains no date (like the empty object above), the *Notification service* uses the current date. So you can also send notifications for another day by specifying its date in the body.

Now you can push the *Publish message* button to send the message. If all goes according to plan, the *Notification Service* will pick up this event, check whether there is a maintenance job scheduled for today (for which no notification has been sent yet) and send a notification email to the customer. This email should be visible in the MailDev in-box:

![](img/notification-email.png)

## Testing invoicing
To test the *Invoice Service*, make sure you have scheduled a Maintenance Job for today. Now first complete this Maintenance Job on the *Workshop Management* screen.

The *Invoice service* reacts to the *DayHasPassed* event that is normally published by the *Time service*. But in order to speed this up, we'll publish such an event using the RabbitMQ Management Dashboard. See the description of how to do this under *Testing Notifications* above.

If all goes according to plan, the *Invoice Service* will pick up this event, check whether there are any finished maintenance jobs for which no invoice has been sent yet and send an invoice HTML email to *Presto Print* (a fictitious printing company that will print and snail-mail the invoice to the customer). This email should be visible in the MailDev in-box:

![](img/invoice-email.png)

## Testing failure handling
Pitstop is built to cope with failing components (see [Reliable messaging](Reliable%20messaging) and [Resiliency](Resiliency)). Here are some experiments you can do to see this in action (when running with Docker Compose):

**Publishing events while RabbitMQ is down**  
Stop RabbitMQ (`docker stop rabbitmq`) and register a new customer in the web-app. The registration succeeds, because the event is stored in the outbox of the *CustomerManagementAPI*. Start RabbitMQ again (`docker start rabbitmq`). Within a couple of seconds, the *CustomerRegistered* event is published and handled by the other services (check the Seq logging).

**Dead-lettering**  
Every queue in RabbitMQ has a dead-letter queue (`<queue>.dlq`), where messages end up that could not be handled. To see this happen, publish a message on the *Pitstop* exchange (as described above) with an invalid JSON body (e.g. `this is not JSON`) and header *MessageType* with value *CustomerRegistered*. Go to the *Queues* tab in the RabbitMQ Management Dashboard: the message has ended up in the dead-letter queues of the services that handle this event (e.g. `Invoicing.dlq` and `Notifications.dlq`).

**Mail-server down**  
Stop the mail-server (`docker stop mailserver`), finish a maintenance job and publish a *DayHasPassed* event. The *Invoice service* stores the invoice, but can't send it (you will see errors in the logging). Start the mail-server again (`docker start mailserver`) and publish another *DayHasPassed* event. Now the invoice is sent, exactly once.


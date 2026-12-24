To make sure you can see what's going on with the application, a lot of informational, warning- and error-logging is emitted. This logging can be seen in on the console (output of docker-compose). But a better way to look at this logging is using the Seq server that is part of the solution. If you start the application and it for some time, point your browser to [http://localhost:5341](http://localhost:5341) and you will see the Seq console with all the logging information:

![](img/seq.png)

See [https://docs.getseq.net/docs/query-syntax](https://docs.getseq.net/docs/query-syntax) for more information on how to use the Seq console to search and filter the logging information.

> The Auditlog service only sends the type and id of each message it receives to Seq. The full messages contain personal customer data (names, addresses, email addresses), so those are only written to the audit log files (in `src/.containerdata/auditlog` when running with Docker Compose).

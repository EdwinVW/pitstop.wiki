# Pitstop - Garage Management System

The [Pitstop repository](https://github.com/EdwinVW/pitstop) contains a sample application based on a Garage Management System for Pitstop - a fictitious garage / car repair shop. 

This wiki contains more information about the solution and instructions on how to build, run and test the application using Docker-compose and Kubernetes.

The primary goal of the Pitstop sample is to demonstrate several software-architecture concepts like:
  
* Microservices  
* CQRS  
* Event driven Architecture (publish/subscribe via a message broker)  
* Event sourcing  
* Domain Driven Design (DDD)  
* Eventual Consistency  
* Reliable messaging (transactional outbox, at-least-once delivery, idempotent consumers, dead-lettering)  

how to build services that are robust and observable:

* Resilience (retries for transient failures, health checks)
* Centralized, structured logging
* Consistent API error handling (ProblemDetails)

how to use container-technologies like:

* Docker (and Docker Compose)
* Kubernetes (plain manifests and Helm)
* Istio (service-mesh)
* Linkerd (service-mesh)
* Service-mesh scenarios like canary releases, traffic mirroring and fault injection

and how to implement automated tests:

* Unit tests (domain logic, APIs, message handlers and the messaging infrastructure)
* Automated UI tests

Also see the [Arc42 architecture documentation](https://github.com/EdwinVW/pitstop/blob/master/docs/arc42/arc42.md) in the `docs` folder of the main repository for more information on the application's architecture.

See the [release notes](https://github.com/EdwinVW/pitstop/blob/master/RELEASE-NOTES.md) in the main repository for recent changes and upgrade instructions.

![](img/pitstop-garage.png)

> This is an actual garage somewhere in Dresden Germany. Thanks to Thomas Moerkerken for the picture!

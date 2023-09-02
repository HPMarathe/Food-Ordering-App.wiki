# Notes

### Monolith vs Microservice Architecture

**Monolith**

* In monolith we have all of this services together in a single project. - API, SMS sending, UI, Authentication, connnection of DB ,etc.
* If we want to do a single change we have to build & deploy all of the application again & again after a single change.
* In this you will have to use one tech stack.



**Microservice**
* In microservice we have all of this services together in a single project but it is build as the separate entity. - API, SMS sending, UI, Authentication, connnection of DB ,etc.
* So all of this projects are deployed on different ports.
* So if we want to change code we can change & build it on as the separate entity.
* In this we have separate projects, for each of the service.This is known as separation of concern.
* It follows a single responsibility principle.This means all of the teams are working on their independent service.Every service will have their own  deployement cycle.
* In this you can use multiple tech stack.

### How will these sevices deployed & then interact with each other in microservice?
On different ports you can deploy different services.All of this services will be mapped to same url.For interaction they will call a different api/port.


Which one is better?
Depends on your use case.
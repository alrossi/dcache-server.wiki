*Work in progress*

## Replicable services

A multi-server ZooKeeper deployment and multipath cell messaging lay the foundation for redundant services in dCache. This document does not provide any information on specific services, but we do outline how the above features are used by dCache to provide redundant services.

Many services are trivial or almost trivial to replicate. The main challenge for such services is to let other services locate all instances. Named queues play a key role for such a setup in that all instances of a service subscribe to a common named queue. Thus other services don't care which instance they communicate with - they just send a message to the named queue and one of the instances of the service will read the request. 

Some services may have some background tasks that only a single instance of the service should run. Such coordination is performed through a leader election protocol running over ZooKeeper.

This kind of service replication has been made explicit in the dCache configuration language. Every type of service has a `*.cell.replicable` property that indicates if such a service can be replicated as outlined above. This property is not an indication of whether there can be more than one instance of a particular service, but whether a single logical instance can be replicated for redundancy and/or load balancing. The concept of a logical service is reflected in the newly introduced `*.cell.service` property, that assigns a name (a cell address) to a logical service. `*.cell.replicable` indicates 

Such instances must obviously share the same configuration and possible the same database backend. 

To provide an example, it makes perfect sense to have
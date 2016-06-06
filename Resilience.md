## The New Resilience Service

With version 2.16, dCache introduces a new service for creating and managing multiple permanent copies of a file.  This **Resilience** service is intended to replace the **Replica Manager** (see the _dCache Book_, [Chapter II.6](https://www.dcache.org/manuals/Book-2.14/config/cf-repman-fhs.shtml)).  While the latter continues to remain available in 2.16, it is considered deprecated.  Users are encouraged to adopt the Resilience service as soon as possible, as the Replica Manager will eventually be eliminated.

### The (original) Replica Manager: history and limitations

Early on in its development, dCache sought to provide for file durability and availability in the absence of a tertiary storage system.  The Replica Manager, or replica service, was created for this purpose.  It used pool-to-pool (p2p) copying to guarantee that the number of locations, or "replicas", for new files met at least a default minimum (2).  It would maintain this minimum by creating additional copies should one or more pools containing that file become unreadable, and by eliminating extra (or redundant) replicas when the old locations once again became accessible.  The manager relied on a special pool group in order to distinguish pools under its control from the rest of the dCache installation; thanks to this partitioning, dCache could be run in what was referred to as "hybrid" mode, with replication coexisting alongside back-end storage and retrieval.

While improvements and fixes have been applied to the Replica Manager, there has been no significant modification since 2007.  In particular, this service utilizes a rather heavyweight set of database tables; since it was written prior to the inception of the Chimera namespace, much of this data now ends up being a duplication of what is stored there.  Moreover, the Replica Manager's tables are populated by querying the pool repositories, which is not as reliable a source of information as the namespace.

The manager handles only `NEARLINE` files that are prevented from being stored to tape by using the `lsf=precious` setting on all pools in the "resilient" pool group under its control.  This pool setting has now been superseded by the `RetentionPolicy` and `AccessLatency` concepts. It is thus a legacy option and replication should not be based on it; furthermore, defining replication in terms of pool configuration is intrinsically incorrect to begin with.

Finally, there is a certain brittleness both in the way the manager defines replication requirements, and in its ability to satisfy them.  First, replication is determined by a global range (minimum <= N <= maximum) for _all_ files in the pool group.  Second, the manager does not handle more than one such group. To simulate the existence of multiple such groups, it is necessary to run as many managers as the pool groups one wishes to make resilient.

### Resilience: Requirements and Design

There continues to be a need to provide for file replication inside of dCache, and to make use of it within a broader set of Quality-Of-Service requirements. It was therefore desirable to re-evaluate how replication requirements should be defined and met. These considerations led to the decision to re-implement this service from scratch.  In order to distinguish it from the older service, we call it simply "Resilience".


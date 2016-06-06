## The New Resilience Service

With version 2.16, dCache introduces a new service, called "resilience", for creating and managing multiple permanent copies of a file.  This new service is intended to replace the "replica manager" (see the _dCache Book_, [Chapter II.6](https://www.dcache.org/manuals/Book-2.14/config/cf-repman-fhs.shtml)).

### The (original) Replica Manager: history and limitations

Early on in its development, dCache sought to provide for file durability and availability in the absence of a tertiary storage system.  The **Replica Manager**, or _replica service_, was created for this purpose.  It used pool-to-pool (p2p) copying to guarantee that the number of locations, or "replicas", for such files met at least a default minimum (2).  It would further maintain this minimum by creating additional copies should one or more pools containing that file become unreadable, and by eliminating extra (or redundant) replicas when the old locations once again became accessible.  The manager relied on a special pool group in order to distinguish pools under its control from the rest of the dCache installation; thanks to this partitioning, dCache could be run in what was referred to as "hybrid" mode, with replication coexisting alongside back-end storage and retrieval.

While improvements and fixes have been applied to the Replica Manager, there has been no significant modification since 2007.  In particular, this service utilizes a rather heavyweight set of database tables; since it was written prior to the inception of the Chimera namespace, much of this data ends up being a duplication of what is stored there.  Moreover, the Replica Manager's tables are populated by querying the pool repositories, which is not as reliable a source of information as the namespace.

The manager handles only `NEARLINE` files that are prevented from being stored to tape by using `lsf=precious` settings on the pools in the "resilient" pool group under its control.  This pool setting has been superseded by the Retention Policy and Access Latency concepts, and is thus a legacy option; furthermore, defining replication in terms of pool configuration is intrinsically incorrect.



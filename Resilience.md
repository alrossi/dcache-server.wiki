## The New Resilience Service

With version 2.16, dCache introduces a new service, called "resilience", for creating and managing multiple permanent copies of a file.  This new service is intended to replace the "replica manager" (see the _dCache Book_, [Chapter II.6](https://www.dcache.org/manuals/Book-2.14/config/cf-repman-fhs.shtml)).

### The (original) Replica Manager: history and limitations

Early on in its development, dCache sought to provide for file durability and availability in the absence of a tertiary storage system.  The **Replica Manager**, or _replica service_, was created for this purpose.  It used pool-to-pool (p2p) copying to guarantee that the number of locations, or "replicas", for such files met at least a default minimum (2).  It would further maintain this minimum by creating additional copies should one or more pools containing that file become unreadable, and by eliminating extra (or redundant) replicas when the old locations once again became accessible.  The manager relied on a special pool group in order to distinguish pools under its control from the rest of the dCache installation; thanks to this partitioning, dCache could be run in what was referred to as "hybrid" mode, with replication coexisting alongside back-end storage and retrieval.

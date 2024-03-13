- [What is it?](#what-is-it)
  - [Array \& volume level 1-to-1](#array--volume-level-1-to-1)
  - [Volume level 1-to-1 (Array level Fan-in)](#volume-level-1-to-1-array-level-fan-in)
  - [Volume level 1-to-1 (Array level Many-to-Many)](#volume-level-1-to-1-array-level-many-to-many)
  - [Volume level 1-to-Many (Fan-out)](#volume-level-1-to-many-fan-out)
  - [In-Array Replication](#in-array-replication)
- [What else is it?](#what-else-is-it)
- [Why do it?](#why-do-it)
- [What are the Caveats \& Considerations?](#what-are-the-caveats--considerations)

# What is it?

This is a deliberately generic look at Storage Array level data replication - i.e. copying & synchronizing data between distinct Storage Arrays. Understanding the concept from a distance, at least, should be straight-forward. There are many intricacies and details on how the data is replicated - at what level, and how it is kept in sync - that are not addressed here. As ever, the use-cases need to be defined to guide the requirements, design and implementation.

The sub-sections below all describe replication topologies that are available from some vendors products today. There are use-cases for them all.

## Array & volume level 1-to-1

The most basic form of off-array replication would look like this:

![image](images/Basic%20Off-box%20Data%20Replication.drawio.png)

Yes, that is really generic & basic:

* It assumes array-level pairing - 1 source array can replicate data to 1 other (remote) destination array.

* It assumes volume-level replication - 1 source volume can be replicated to 1 identically-sized destination volume.

* Older products from some (older) Storage Vendors implement this. It is simple, if nothing else kind can be said…

Some more points, that are relevant to subsequent sections as well:

* The “Network” could consist of standard routed TCP/IP or, instead, through storage-fabric-extension technologies (e.g. FCIP, layer-2 VLAN extension/tunnelling technologies) facilitated by the network equipment that is transparent to the Storage Arrays. The sky really is the limit for network topologies that could facilitate this type of replication.

* Very often, the use-case / SLA may dictate extremely low-latency networking is required - that discussion is beyond the scope of this document, but would definitely be a key consideration in designing & implementing a data-replication feature.

* The data replication is not required to use a standard block-storage-protocol - the hosts do not participate in this replication - it’s an array -to- array operation and so the vendor can implement in whatever way makes most sense. It can be performed using entirely proprietary methods

    * This typically limits data-replication to being only offered between arrays from the same vendor, and even within the same product-family. It is part of the vendor’s value-add after all - not a standards based / host-facing feature.

    * the simplest method would be the equivalent of reading each block of data from the source volume and sending it to the destination - but then “how to keep in sync”?

    * more sophisticated methods might involve exploiting the knowledge of the internal/on-disk format/structures of the data that only the storage array has visibility of (e.g. de-dupe awareness) - this typically comes in to play when keeping the volumes in sync, efficiently, quickly…

* a common challenge with replication is handling/continuing replication between arrays with different versions of the (same) Storage Operating System. Any advances in a new version may break compatibility with older versions. At a minimum, such compatibility/interoperability needs to be tracked, to allow customers to factor this into their upgrade planning.

* who “drives” the replication? Is it a “push” from the source, or a “pull” from the destination? Each vendor makes this design decision for themselves - there’s no particular standard.

## Volume level 1-to-1 (Array level Fan-in)

If we allow a many-to-1 relationship between the arrays, then multiple “source” arrays can replicate data to a common “destination”.

![image](images/Fan-in%20Replication.drawio.png)

* This configuration is more flexible and makes more efficient use of the Storage Array filling the “destination” role.

* For a use-case where the objective is to produce identical/in-sync copies (at the block-level) of primary/production data, this is a popular configuration.

* From the customer’s perspective, the spend is likely less than it would be for the 1-to-1 array-level pairing option of the previous section.

* It is still 1-to-1 at the volume level - each volume can have up to 1 replica on a separate array.

## Volume level 1-to-1 (Array level Many-to-Many)

If we allow each array to be paired with multiple other arrays (as has effectively already been achieved in the previous section, for the destination array), and we avoid pinning the role (source or destination) to that pairing - but rather pin it to the individual volumes in each replication relationship - then we can achieve many-to-many replication:

![image](images/Many-to-Many%20Replication.drawio.png)

this diagram is deliberately uneven/assymetric to emphasise that:

* the volume-level relationships determine who is the source and who is the destination

* the arrays may be performing either or both roles

* it can, in the absence of sensible customer data-management policy, get messy - imagine that diagram above, but where there are 100’s of volumes, not just 5 pairs!

## Volume level 1-to-Many (Fan-out)

Finally, the last off-box data-replication topology that we’ll discuss here is where a single source volume may be actively replicated to multiple destination volumes concurrently.

![image](images/Fan-out%20Data%20Replication.drawio.png)

This option implies that the source volume must track the status of each relationship separately - we cannot assume all destination replicas are always in sync as any one of them may incur downtime from time-to-time while the others remain online and in-sync. Also the respective network connections may be of different speeds and levels of availability. One way to achieve this is through using internal-snapshots as replica check-points - a separate snapshot can be used for each relationship.

## In-Array Replication

This is not necessarily distinct from the Many-to-Many section earlier - it can be seen as an edge-case where the source & destination array of a replication relationship could be the *same array*.

Having moved the source/destination “roles” to the individual volume-level, there’s no reason why both source and destination could not be the same. In many cases the solution to this (making a copy of a volume on the same array) might be better served by a combination of volume-snapshot (quicker, lower-footprint) and volume-clone operations. However there are situations where replication might instead be the solution.

![image](images/In-array%20Replication.drawio.png)

Some things that this highlights (that previous sections did not):

* no network is required for In-array volume replication - most of the complexities of transporting the data between the source & destination should be removed

* the diagram deliberately depicts the source and destination volumes in separate “Pools” - where a Pool is a deliberately generic representation of a distinct construct that combines physical-storage-hardware + redundancy + data-placement

    * the point is that the replication is deliberately separating the source and destination hardware - but not necessarily on separate arrays.

# What else is it?

Besides the range of replication topologies provided (and discussed in the previous sub-sections), here are some other typical sub-features that customers might expect of a data-replication feature:

* ability to pause & resume replication without full-resync-on-resume - status-tracking

* ability to reverse the direction of replication (e.g. promote a replication destination to become a source volume)

* ability to instantiate (& terminate) a replication relationship at any point in the lifecycle of a source-volume - not only at the time it is created

* types of replication such as (these terms are not industry-standard - vendors tend to adopt their own terminology for replication - so do not assume their feature-set based on name only - always look closer!)

    * fully-synchronous (RPO 0: full-speed, remote-ack before host-ack)

    * semi-synchronous (RPO > 0, but still small: full-speed, best-effort - host-ack before remote-ack)

    * scheduled (RPO as per schedule: update on a preset and re-configurable schedule)

    * ad-hoc (RPO arbitrary: update only in response to storage-admin initiation, or triggered by the host (via API) on completion of some event (e.g. backup completion))

    * throttle-control (e.g. over WANs where there may be competing, higher-priority, traffic)

* API-control

  * enabling replication-control operations to be perfomed through automation frameworks, and from the host(s) actually consuming the data, who alone control/are-aware-of its state-consistency

* as part of a more sophisticated DR feature: RTO minimized. This might include replicating non-data config such as:

    * volume-mapping config, and associated host-definitions

    * snapshot schedules

    * metadata such as tags that identify owner, content-type/lifecycle, source-volume, …

* more…?

# Why do it?

Here we’ll take a look at use-cases for off-box data replication:

* Disaster Recovery (DR)

    * if the main DC goes up in smoke - at least we have a safe copy of “important” data in another location

    * or the customer may have a larger DR design that involves rapidly enabling business operations to run using this DR replica - in which case extra features are required of the replication such as the ability to make the replica read-write, and ultimately to reverse the direction of replication when the prod site is re-instated.

    * this could be driven by regulatory compliance (Govt, Finance/Banking, Military, Health) or investors or simply by the perceived business cost of not doing it

* Backup

    * some vendors have invested in data-replication that can function as (part-of) a data-backup solution, especially when using volume-snapshots as the object of replication. This makes sense from the perspective of offloading the heavy-lifting task of performing the data-movement to the storage arrays.

    * However this does need careful consideration, from a commercial/strategic position, as partnering backup-product vendors may see it as competitive

* Data-migration - when we read “replication”, by default we might imagine a continuous keep-in-sync scenario.

    * But like everything, it must be started, and can be ended.

    * Using replication as data-migration tool can be handy as it is volume-level (i.e. includes entire filesystem, not just file-data) and is typically faster than host-to-host data-copy.

    * Replication’s keep-in-sync feature also allows the time-consuming initial copy to be performed in advance, while the primary user-application is online, and left established until cutover to the new array is ready to be performed, where a final incremental replication run can quickly complete the migration in a (relatively) small outage window.

    * This might be part of a tech-refresh - e.g. from old -to- new arrays.

    * or it might simply be a migration from old disk-shelf/drawer/enclosure to a new one - on the same array (see the In-array replication topology option above).

    * or it might be a multi-national-corporate relocating resource - e.g. as a result of new data-privacy laws that require data to stay in-country or in-region.

    * or it might be a service-provider re-balancing resource utilisation among their data-centers…

    * Storage level replication:

        * greatly simplifies these migrations

        * reduces the cost of Professional-Services to the customer

        * endears the vendor to the customer - which in turn reduces the friction for future tech-refreshes and expansion

* Edge / Remote read-only access.

    * Depending on the implementation, the destination replica volume’s data may be accessible in a read-only form - which might be sufficient for some use-cases - e.g. broadcasting, cloud-to-edge scenarios that prohibit direct access to the more secure location of the primary data

    * some vendors view this type of functionality as a remote-cache, or edge-cache. It’s about making data more accessible, in a geographical sense.

* Prod-to-dev data-set refreshes

    * this is more commonly a use-case for which volume-snapshots & clones are the solution

    * however if the customer’s policy is that dev data-sets should not even reside on the same storage hardware as prod - then replication is one way to provide that copy.

    * essentially this is the same as the Data-migration scenario above, except that it may be a regular/repeated operation rather than for a special occasion such as tech-refresh.

* Rapid cloning of datasets

    * again this is more commonly a use-case for which volume-snapshots & clones are the solution

    * but as soon as that cloned data is required off-array - replication is instead the way to go.

* more…?

# What are the Caveats & Considerations?

* data replication requires compute and network resource from the storage arrays - which varies according to the number, capacity and data-change-frequency of the active replications (& the efficiency of the implementation)

    * as an extreme case, fully synchronous replication demands rapid response between the participating arrays and, when that struggles to keep up, it can tie up precious resource such as waiting-to-be-replicated buffers that can impinge on regular IO

    * hardware & software design will need to factor this in

* this load adds to that already generated by the hosts (ditto, as above)

* priority needs to be considered, when host IO and replication are both active on an array, and resource-contention arrives - who wins? Is it simply “host IO is always first” - or are there SLAs to consider - does the software have the ability to do that?

* should the data replication and host IO share the same physical NICs on the Storage Array?

    * does the array have expansion headroom to add separate NICs in order to separate these

* does the replication need to traverse the wild-west (i.e. less-secure, less-predictable, lower-bandwidth, higher-latency, 3rd-party provisioned/owned/controlled networks)?

    * if so, who is responsible for data-in-flight-encryption?

        * Should it be end-to-end between each array?

        * Or should we offload that to the network team to route it through a VPN?

    * This will also feed in to the previous question/answer: the storage fabric should be a closed, non-routable network - meaning that if replication data needs to reach far-away destinations, then it should be heading out over separate NICs that are not connected to the storage fabric.

* more…?


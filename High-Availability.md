- [Introduction](#introduction)
- [What’s so hard to understand?](#whats-so-hard-to-understand)

# Introduction

Recently I was reminded that there are multiple interpretations of the term **High Availabilty**, or **HA**.

* It is much *more than a storage concept*.

* At the very highest level it refers to ensuring some **service(s) or data is available** to the end users *most* of the time - enough of the time to *avoid breaking the upstream consumers* of those services or data.

* When it comes to service-level-agreement contracts (**SLA**s) or quantifying the reliability of a product, levels of availability are typically expressed as a percentage of time, and perhaps the most common target value for that is 99.999% - often referred to as “**5 9’s**”.

    * this permits up to an average 5 minutes, 15 seconds per year of downtime.

* The term Cluster is often used to describe a group of hosts (and sometimes an application’s instances) that together provide 1 or more services in a form of HA.

# What’s so hard to understand?

So far this sounds pretty simple - so what’s the big deal, what’s to be confused about?

HA is not a formally defined standard in the same way as SCSI, or ALUA. Vendors use (& abuse) common terms to mean different things - even between their own product lines!

The reality is that there are more subtleties to this than may first meet the eye:

* for any service or data to be available, it is implicit that all the layers on which it depends are also available - i.e. the *entire stack* is available

    * not every layer in the stack need be HA aware, although it does usually need to provide redundancy. HA needs to be present at some layer, and be capable of managing those redundant layers

    * and we need to understand the implications of that.

* Some applications may provide their own HA - aka clustered or cluster-aware applications. These applications may, or may not, rely on lower-level clustering. Examples:

    * Samba has a clustered mode.

        * To be functional, to the end-users, Clustered Samba still relies on the underlying filesystems (which contain the shared folders) to be clustered - concurrently available on all nodes across which the Clustered Samba instances are running

    * Oracle RAC (Real Application Cluster) is an example of an RDBMS that is cluster-aware

        * and likewise requires the filesystems, upon which the data-files live, to be clustered (or use an Oracle-managed storage layer such as Oracle’s ASM (Automatic Storage Manager))

* For non cluster-aware applications, high availability may still be possible if:

    * a service-management framework is running which manages & monitors the application instance(s), bringing them up on healthy nodes as required when other instance(s) fail (possibly due to the underlying node becoming unhealthy or unavailable) - aka failover.

    * the application clients (aka the service clients) can recover connections/sessions and state with the application after a failover event. Typically this is time-sensitive and may require special handling where stateful sessions are involved.

* availability is almost always a “team effort” - in that it is achieved via mechanisms on both the client/initiator and server/target sides - and also via the network across which they communicate.

* The more *aware* each side is of the other - and the more *intelligence/recovery-mechanisms* each side is equipped with - the more *overall availability* can be achieved. Examples:

    * Block storage (iSCSI, FCP, NVMe-oF):

        * initiator side: multiple physical initiator NICs/HBAs and ports, multipathing subsystem, ALUA, 

        * target side: multiple physical target NICs, ALUA; multiple (minimum 2) nodes capable of accessing & serving the data

        * SAN: multiple physical fabric switches and paths between initiator host and target controller(s)

    * File storage

        * SMB v3.x added so-called durable-handles (requires support on the client and server side) and persistent handles to enable more seamless failover handling

How some other vendors view it:

| HA Terminology | Vendor | Product | Context | What it means |
| -------------- | ------ | ------- | ------- | ------------- |
| Active-active  | NetApp | ONTAP   | File Storage | Multiple front-end services can be running concurrently across multiple nodes within the cluster - but each backing data-volume (& front-end data-IP) of an individual service is physically served by only 1 node, at any point in time. The illusion of active-active is achieved via data being passed thru cluster-internal networks from the vol-owning node to the front-end serving node.   |
|                |        |         | Block Storage | Volumes (LUNs) can be served concurrently from multiple nodes within the cluster - but each individual aggregate (& its contained volumes) is physically served by only 1 node, at any point in time. An aggregate is not accessible concurently from multiple nodes! When a non-optimized (e.g. ALUA ANO) path is addressed directly by an initiator, the illusion of active-active is achieved via data being passed thru cluster-internal networks from the vol-owning node to the front-end serving node. |
|                | **Anyone else** | all | Block Storage | *LUNs can be accessed symmetrically* via all accessible front-end ports, and *ALUA is typically not necessary*. Simple round-robin can suffice. In practice this is often *achieved via built-in Front-End Directors* in the storage target that direct traffic to the relevant (active!) backend node(s)/path(s). Such separation between these front-end directors and “who really owns the data right now”, decouples & masks the backend implementation entirely from initiators. It also usually has the side-effect of providing a lot *more front-end ports* due to the specialized nature of the Directors. |
| Active-passive | Several | Entry-level | Block Storage | Node-level HA. All LUNs are served from a single-node at any point in time. Typically failover occurs only when the active node fails or senses a condition (e.g. front-end-ports-down) that would disrupt service. |
| TBC... | | | | |


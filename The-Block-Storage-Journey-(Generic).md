- [Introduction](#introduction)
- [Local Block Storage](#local-block-storage)
- [Network Block Storage](#network-block-storage)
- [Multi-Initiator Network Block Storage](#multi-initiator-network-block-storage)
- [High Availability Network Block Storage](#high-availability-network-block-storage)
- [Multi Fabric HA Network Block Storage](#multi-fabric-ha-network-block-storage)
- [Multi-pathed Block Storage](#multi-pathed-block-storage)
- [Shared Block Devices - Clustered Filesystems](#shared-block-devices---clustered-filesystems)

# Introduction

Come with me on this journey through time & tech chronicling the evolution of block-storage.

Visually, we’ll focus on the “Storage stack” which refers to the layers required to facilitate fully functioning host(s), running applications (or IO generators in lieu-of) that perform data IO - specifically through filesystems atop block storage. i.e. from Application to data-at-rest on storage hardware.

* The sections in this page are a **progression** from the **minimal functional** single-host **stack**, through to the more **complex many-to-one scenarios**.

* each section attempts to build on the previous sections as an evolutionary step.

    * however there are also revolutionary steps when you look closely - e.g. the introduction of Vendor-specific technology into the Storage target - and then the extension of that into more areas of value-add.

* They are all deliberately generic, product-agnostic and yet often mentioning examples or indications of common components that are used to implement the various layers or communication between them.

* The **arrows point in the direction of IO requests** - _not the direction of the payload_ (which would be opposites for read and write). So in the “stacks” below, the arrows are always pointing down - from the initiator toward the target. Regardless of whether the request is for read or write (or inquiry, or …), the request originates from the upper layers and is directed at the lower layers.

# Local Block Storage

_In the beginning_* there was local, in-host, block storage only. Every computer was self-contained w.r.t housing, powering, monitoring (& consuming - yeah that too) the block-storage needs of the user’s applications.

* This is the simplest possible stack and useful as a baseline / starting-point.

![image](images/Local%20Storage%20Stack.drawio.png)

\* = the beginning of Linux, at least. External and shared storage were already a thing, although they tended to require a full stack from a single vendor. Standards? Meh.

# Network Block Storage

As data-centers became packed with servers, with sometimes modest or uneven utilisation of the hardware resources - including the internal block-storage within each host - the opportunity to achieve increased efficiency through centralisation was recognised. And so the ancestor of our hero arrives: **Networked storage was born** - including Networked Block Storage.

Extracting the block storage hardware away from the end-user application host, to a storage target, is depicted below. Note:

* In the Storage Controller Target section - the distinction between:

    * the outward-facing (upper layer) Open Standards Based front-end.

    * and the vendor-specific (lower layer) implementation of the backend.

        * This is an area where each Storage Vendor has the opportunity to use their own Intellectual Property (IP) to positively differentiate their product.

        * This is typically where some form of data-redundancy is implemented to protect the customer’s data from individual disk-failure. For decades this has often been achieved by varying forms of RAID, although can be as simple as disk-mirroring or disk-block-mirroring.

* Storage Target management interfaces have been deliberately ignored - this is focusing on the datapath only

* multipathing and HA are not yet included/addressed.

* The filesystem layer is still owned by the initiator host. Only block-storage requests go out across the network

![image](images/Network%20Block%20Storage.drawio.png)

# Multi-Initiator Network Block Storage

With the storage target having been abstracted/extracted from the host, and a network/fabric being inserted between them, as seen in the previous section, we can leverage that to provide block storage devices to *mulitple initiator hosts concurrently*.

And so the **Storage Area Network**, or **SAN, is born**.

![image](images/SAN%20basic.drawio.png)

# High Availability Network Block Storage

In the previous section we’ve consolidated the physical storage of multiple initiator hosts into the Storage Controller (Target) and gained efficiency as a result of the fan-in. This creates a new risk: the target has become a single-point-of-failure (SPOF) to many hosts. The response from Storage vendors to this was the category now known as the **Highly Available Storage Array**.

They added High Availability (HA) into their products - which are then typically referred to as an “Array”, “Cluster” or with slightly more specific terms such as “HA Pair”. The internal implementations can be highly proprietary, and vary in terms of the hardware and inter-node comms, granularity of control and per-node component-redundancy vs node-level redundancy. However, in most cases HA is not transparent - the initiator hosts are aware of the multiple nodes/controllers/targets that make up an HA block storage array and/or are aware-of/impacted-by the (hopefully brief!) time taken to pass control between the nodes.

On the one hand, the preference is to stay with the intent of this page - to remain generic and keep away from specific implementations:

* However the diagram would then be overly simplistic (a representative black-box) that would likely frustrate the reader with it’s lack of clarity as to how HA is achieved.

* Instead, the diagram below depicts the most basic form of storage target HA - the Active/Passive HA Pair.

    * in this form, 1 node is owning & serving all the storage until such time as it either fails or is administratively forced to failover and the passive node takes on the Active node role.

    * The passive node is not serving any IO - however the initiator hosts are aware of it and that it is presenting “standby” paths to the storage.

    * Some (vendor-specific) inter-node comms deals with ensuring synchronised metadata and configuration.

    * The depiction below is a “shared-everything” or “shared mostly” architecture where the same physical storage can be passed between the nodes for control of reading & (most importantly!) writing. There exist alternatives termed “shared nothing” where nodes own their own physical storage and the array/cluster performs some type of replication or erasure coding that spans nodes.

![image](images/HA%20network%20block%20storage.drawio.png)

# Multi Fabric HA Network Block Storage

So far the storage network (aka storage fabric) has been largely glossed over and depicted by that amorphous orange blob (albeit with a gradient - gotta love the gradient…?). It is comprised of hardware (e.g. FC/Ethernet/IB switches, cables) and software (from said switch-vendors) and thus is another failure domain. The standard solution to this is **Redundant Storage Fabrics**.

This step adds redundancy to the SAN/Fabric layer. The precise topologies for these differ slightly depending on the media and, sometimes, the scale:

* with Fibre Channel (FC) it is typical for each initiator host to be connected to at least 2 distinct fabrics - the fabrics themselves never inter-connect. Note that this does not preclude the use of Inter-Switch-Links (ISL) - each fabric can be comprised of multiple switches. The point is that boundaries will be established such that 2 (at minimum) independent, non-intersecting, fabrics will be present and providing SAN connectivity to production hosts.

* with Ethernet, the switches comprisng the storage fabric layer are usually all inter-connected so that while there are multiple redundant paths thru the fabric, at the end of the day it forms a single large fabric.

    * due to the huge scale possible with Ethernet, and the sophisticated protocols available over it, there are many topologies possible including meshed, spine-and-leaf, …

* For the sake of highlighting the SAN redundancy, the following diagram shows the fabrics as separate (to emphasise that there are more than 1), but some implementations may in fact involve interconnecting them (see above). 

![image](images/Multi_Fabric_HA_Storage.drawio.png)

# Multi-pathed Block Storage

As shown in the top-half of the above diagram, in order for the hosts to use the redundant SAN fabrics, they must have physical connections to all those storage networks. This creates multiple physical paths between each host and each of the network-block-devices presented to it from the HA Storage Array. 

Note that *redundant storage fabrics are mostly passive* - they provide redundant paths, can help with path-status-sensing via topology notifications, and provide static path-control via forms of ACLs (e.g. zoning in FC) - but at the end of the day it is up to the initiator hosts and storage targets to identify intelligently, and select, the best path(s) for requests and responses to take. And so **initiator-host multipathing is born**.

Note: The term “path” is used in all these contexts:

* **physical paths** - in the diagram below there are 2 paths through the fabric to the network block device.

    * note that if the fabrics were interconnected (e.g. as is typical with Ethernet, IB), then the number of paths could increase due to the cross-fabric paths that could become available (not-withstanding the use of ACLs to limit/prevent this)

* **logical paths** - some block-storage protocols (e.g. iSCSI) support multiple sessions being established between the same initiator port and target port (aka portal) - this creates logical paths that will be a multiple of the number of physical paths. So:

    * the number of logical connections should be = # sessions x # physical paths.

* **device paths** - each network block device (e.g. LUN) from the same target or HA Array will be (or should be - but this is not always guaranteed, beware!) visible via every logical path (see above) present. So:

    * the total number of device paths should be = # LUNs x # logical paths.

The hosts therefore need to have support in their Operating System (OS) to understand:

* how to identify which paths belong to the same block device on the target

* how to sense the current state of each path (e.g. active, standby, failed, …)

* which paths to send IO requests down, given that the upstream application knows nothing about all the complexity that is sitting just beneath the filesystems which store its data

* how to handle path-failures, path-state-changes, and target-failures/session-reestablishment

This functionality adds no new hardware to the diagram above, but it is instead achieved with new layers being added at the lowest level of the Linux Initiator host - so we’ll revisit the expanded form of that diagram and add the layers there:

![image](images/Initiator%20Multipathed%20Block%20Storage.drawio.png)

# Shared Block Devices - Clustered Filesystems

Our journey so far has covered the evolution of primary block-storage from local-to/inside each host to a centralised network-accessible resource in the HA Storage Array. And so far it has been assumed/depicted that *each host has exclusive access* to the network block devices presented to it. This is the most common use-case for block storage protocols.

However, through extensions/revisions to these protocols (especially SCSI and it’s network-enabled derivatives) the possibility exists for the Storage Array to arbitrate so that multiple hosts can share access to network block devices. Locking mechanisms (e.g. SCSI reservations) provide “safe”/coordinated block-device-layer concurrent access. Additionally, since most end-user applications consume block-storage indirectly via filesystems, the concept of **Clustered Filesystems is born**. Clustered filesystems also require file-locking mechanisms to ensure coherence of the filesystem structures (aka metadata).

Shared-block-device clustered filesystems invariably require a level of host-clustering to achieve the tight-coupling required for both data-coherency and performance. These are often proprietary products (e.g. StorNext FS, Veritas VxFS) that include all the lock-management and inter-host comms software. In the diagram below, the key layers added are the Clustered FS and Lock manager.

![image](images/Clustered%20Filesystems.drawio.png)

Thus concludes this chapter on the evolution of block-storage (generic).

In future editions, where we’ll:

* explore the further evolution of the Storage Array

* discover other forms of network storage where “the blocks stay home”,

* and get all object-ive…

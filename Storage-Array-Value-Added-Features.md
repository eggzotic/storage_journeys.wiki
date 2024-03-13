- [Differentiated Block Storage](#differentiated-block-storage)
- [Value-Added Data Storage Services](#value-added-data-storage-services)

In the previous episode we took a tour through the evolution of block-storage, and met the ancestor of our hero - the HA Storage Array. 

# Differentiated Block Storage

Storage vendors seek (no pun intended) to differentiate their products - both from local block-storage *and* from competing vendors/products - through providing:

* higher performance

* higher availability

* greater ability to scale (e.g. capacity)

* higher resilience levels

* increased physical fabric connectivity options

* and by offering an increased range of associated network block-storage protocols, including emerging players (e.g. NVMe-oF)

Competing on the basis of these mainstream features can be a rat-race and the question is not so much “can they do it to?” as it is “can they do it yet?” or “can they do it faster/better/… than us…today?”

# Value-Added Data Storage Services

The bread-n-butter for the Storage array is to provide block-storage to initiator hosts. But why stop there? 

Stepping outside the “block storage box”, let’s look at other features that can be included to differentiate us. These are either in the datapath - but transparent (e.g. de-duplication, compression) - or  beyond the view of the initiators entirely - and focus on increased efficiency, resilience, data-protection, flexibility, streamlining processes and reducing operational cost.

As these are “value-add” features, rather than core-functionality, many vendors will license these separately (or in “bundles”) - allowing customers to select the feature-set they need, and pay according to what they actually use.

* [off-box data-protection](Off-box-Data-Replication)

* [volume snapshots and clones](Volume-Snapshots-&-Clones)

* Multi-tenancy

* QoS and SLAs

    * applicable to arrays that offer multiple media-types (e.g. HDD and SSD in the same array)

    * and to Service-Provider scenarios where a customer can select (i.e. pay different rates depending on) the levels of performance, resilience and DR

* capacity-efficiency

    * de-duplication - inline, post-process

    * zero-block detection

    * compression

    * compaction

    * \*** description / diagram?

* Advanced Storage Management features

    * off-box multi-array-aware management API (HA?) and UI

    * \*** diagram

* Storage Array-level block-device migration

    * \*** describe FLI equivalent, diagram

* Network file-sharing services layered atop the block-storage array

* Rich REST APIs for:

    * Storage Administration

    * integrating with host/applications, e.g.

        * host-initiated application-consistent snapshots, backups

        * integration with Enterprise service delivery applications such as Service Now (e.g. automated provisioning with approval)

* SDKs for even easier consumption of the Storage Array APIs

    * e.g. Python, Java, PowerShell, …


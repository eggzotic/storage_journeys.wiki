- [Introduction](#introduction)
- [Local Storage Stack](#local-storage-stack)
- [Generic Storage Stack](#generic-storage-stack)
- [Network Storage Architectures](#network-storage-architectures)
- [Disaggregated Network File Storage](#disaggregated-network-file-storage)

# Introduction

The pros & cons, features & limitations, of *network file storage* protocols vs *network block storage* protocols is a long running hot topic in the storage industry. Some vendors simply offer products in both categories - let the market decide :smile: .

The purpose of this page is merely to help with understanding the architecture of these two, side-by-side. When you grasp how each is composed then it becomes easier to understand where they are different (& similar). Again, this page is generic in that it applies to any network file storage protocol (e.g. SMB, NFS, …) and block protocol (*SCSI, NVMe-oF,…).

# Local Storage Stack

Let’s start at the beginning (a very good place to start, I know…)

You may recall seeing this first diagram in the [Storage Journeys](Storage-Journeys-Home) page. This is a good starting point for any end-to-end storage discussion. All the more sophisticated architectures are derived-from, or can be viewed as an extension-of, this:

![image](images/Local%20Block%20Storage%20Stack.drawio.png)

Some points to note:

* all-in-one host

* no network storage protocols present

* filesystem and block devices (& hardware) all inside the host (or possibly via external enclosures, connected via the likes of SAS, NVMe,…)

# Generic Storage Stack

So then, if we dissolve the “container” layers, to focus on the bare storage (incl consumer & provider) components only, we get this:

![image](images/Storage%20Components.drawio.png)

This diagram is deliberately ambiguous as to the owning entities of each component - there is no demarcation between host/client/initiator and server/target/array, and no indication of where the storage-network fits. As we’ll soon see, it is these missing items, when they are added back in, that distinguish *network file storage* from *network block storage*.

# Network Storage Architectures

Naturally, the word “Network”, in Network Storage Architectures implies that a network should be present - across which the storage is accessed. Depending on *where* it is placed, the result is either Network Block, or Network File storage:

![image](images/Network%20Storage%20Architectures.drawio.png)

As the network is effectively the *great divide* between the client/initiator vs the server/target parts, we can fill-out those diagrams above, a little more, like this:

![image](images/Network%20Storage%20Architectures%202.drawio.png)

The points to note:

* the network placement is also the point at which the fan-out can occur.

* there’s a difference in terminology:

    * network **file** storage has *clients* and *servers*

    * network **block** storage has *initiators* and *targets*.

The way I like to summarize it, though, is that the difference is all about who owns the filesystem - note in the diagrams immediately above the placement of the filesystem (yellow) layer:

* in network **file** storage - the **storage-server owns the filesystem**

* in network **block** storage - the **initiator-host owns the filesystem**

# Disaggregated Network File Storage

This final category is an extension, or special case, of network file storage that….actually combines/leverages all the layers. From the diagram above, focusing only on the left-side, we de-couple the parts of the Network File Server like so:

![image](images/Dis-aggregated%20Network%20File%20Storage.drawio.png)

Points to note:

* there are now 2 distinct storage networks - sometimes referred to as:

    * file-network vs block-network

    * storage LAN (file) vs SAN (block)

    * north vs south

    * and potentially, in some implementations, they may even share the same network-switch hardware, separating via mechanisms such as VLANs, class-of-service, QoS, …

* The network file server is focused on providing network-file-protocols to the front-end customer client-hosts, while at the same time it is an initiator-host to the backend block-storage target

* The diagram does not emphasise this but, there is now a possibly **many-to-one relationship between the Network File Server and the Storage target** - or even many-to-many in a large deployment.

* where-ever a network is placed, there is implicitly a many-to-many relationship between the entities on either sides of the network.


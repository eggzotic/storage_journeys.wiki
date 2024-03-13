- [What is it?](#what-is-it)
- [Who’s the Boss?](#whos-the-boss)
- [Object Storage Architecture](#object-storage-architecture)
- [From a Technology perspective…](#from-a-technology-perspective)
- [From a Data Integrity perspective…](#from-a-data-integrity-perspective)
- [From a Functionality perspective…](#from-a-functionality-perspective)
- [From an Application Developers perspective…](#from-an-application-developers-perspective)
- [From a Storage Vendor’s perspective…](#from-a-storage-vendors-perspective)
- [Object Storage Use-cases](#object-storage-use-cases)

# What is it?

It’s storage Jim, but not as we know it!?

Hopefully you’ve already walked through the previous pages on [Network Block Storage](The-Block-Storage-Journey-(Generic)#network-block-storage) and how the [Network File Storage architecture compares with Block Storage](File-vs-Block---Network-Storage-Architectures#network-storage-architectures). But wait, there’s more…

Object storage is, from my perspective (yeah, because I am old…), a relative new-comer to the broader networked storage category. Largely born in the cloud and pioneered by AWS, whose S3 protocol (i.e. *Simple Storage Service*) has become the defacto Object Storage protocol standard, it is now a staple from all major Public Cloud Vendors (AWS, Azure and GCP). Mainstream storage appliance vendors also have developed (or acquired, from those smaller players who initially developed them) Object Storage products that allow private-cloud object storage.

One analogy to describe Object storage in layman’s terms is that:

1. it’s like taking your car to a commercial car-park

1. stopping at the entrance and handing the car over to the Valet to park it for you.

1. The Valet gives you a ticket/receipt which you must present to them later, to have your car fetched

1. But what the Valet does with your car, and where it is put - you have no knowledge, nor do you care (provided that it is eventually returned in the same state as when you handed it over, of course!)

1. Essentially, the organization of the car-park is a black-box to you - your car will be in there, but you have nothing except the ticket/receipt from the Valet as access to fetch it back.

Object storage, being such a high-level direct-to/from-application concept, can be viewed from multiple perspectives, as per the next few sections that take a look at some of these.

# Who’s the Boss?

Object storage *does not attempt* to supersede any previous storage protocol (c.f. NVMe vs SCSI). Instead it is a fresh, application-centric, geo-location-aware data-storage approach to storage. It is designed to be used across large, sprawling, untrusted networks (e.g. the Internet!).

As such, it is:

* inherently multi-appliance and multi-tenant

* and so also multi-SLA. Enter policies…

Policies include the ability to assign different levels of data-protection to differnt objects. Typically this means that the *Object Storage engine controls the level of Erasure Coding* applied to each object, according to some policy definition (i.e. a set of rules). This is in contrast to Block-storage and File-storage where the applications have no visibility, or control, of how the data is protected.

# Object Storage Architecture

Here’s the obligatory blobby diagram (you should be familiar with these now, from reading those earlier pages). Note the different functional components that can be involved. Object Storage products can be multi-component/dis-aggregated. Note also that the client request endpoint is the Gateways - the S3 endpoints. Beyond that point the client has no visibility of what goes on! Hence this diagram is “representative” only - the possible permutations from vendors' products is huge.

There is no concept of multipathing with Object Storage. Instead, S3 clients effectively use REST (possibly wrapped in an SDK) and so will have a single DNS name as part of the endpoint to which they make requests. So it is DNS that provides a form of load-balancing the requests and may apply location-awareness for connecting a client with a “sensibly near” end-point.

![image](images/Object%20Storage%20Architecture.drawio.png)

# From a Technology perspective…

* On the server side, Object storage does not sit alongside of block storage - but rather atop it

    * Object storage is primarily an API, aka a protocol (usually S3)

    * Which means Object Storage products may be sold as software-only - they tend to be more hardware-agnostic than block-storage and file-storage appliance products.

    * Object storage is, by design, a black box to the client, in terms of how data-at-rest is stored

    * which means that implementation, of the on-disk structure of the data, can be totally vendor-specific

    * in practical terms, it will usually come down to something akin to a NoSQL database which, in turn, sits on a….filesystem(!)

* Object storage protocols are built on HTTPS, URLs - rather than low-level block or network-file protocols

    * they are therefore more tolerant in terms of timeouts and topology.

    * and are not as performant in terms of latency

    * nor in terms of single-device throughput (but note that “single-device” qualification)

* To the clients, Object storage is relatively stateless - there are no persistent “mounts” - no system-admin level tasks related to storage are necessary for the application to access the Object Storage

* Object Storage is typically geographically distributed

* The clients are often not running on “hosts” at all - instead being appliances such as mobile phones, tablets - really making storage more reachable to end-user-devices

* Object storage is designed to be reachable across vast, multi-hop and even public networks (think “the Internet!”)

    * it is natively encrypted and latency tolerant

# From a Data Integrity perspective…

* Network Block and File Storage products are measured in part by *Availability* - typically figures such as 5 9s (i.e. 99.999%) representing the amount of time per year that your data should be available & accessible to hosts and applications

* with **Object Storage** the equivalent metric is instead **Durability** - referring to how much of your data should be intact (or not be lost!) after a year.

* Durability is also expressed in “9s” - with 11 9s (meaning 99.999999999%) being the standard that AWS and others offer. Some shoot for even higher numbers.

* Durability is achieved through a combination of replication, erasure coding and geographic distribution.

# From a Functionality perspective…

* Object Storage cuts out the dependency on the underlying host’s storage stack

* The application accesses the Object Storage directly (across the network)

* The possible topologies are almost endless

    * data can be replicated and distributed geographically

    * multiple devices can be loosely coupled for huge scale-out and elasticity of capacity and performance

* Advanced features can be provided such as

    * disaster-resiliency - thru geographic replication

    * multiple client-facing gateways

    * customer-selectable object placement, replication, class-of-storage and retention policies, utilising object metadata

* Object Storage is not a drop-in replacement for either Block or File Storage.

    * whereas most applications access their data through an underlying, already-present, persistently mounted filesystem (that in turns relies on block devices, or network block devices, or networked file storage)

    * Object Storage is an explicitly totally separate way of accessing storage

    * Applications that access Object Storage have been written explicitly to do so - there is no way of substituting one for the other.

    * On the one hand this frees Object Storage to support a feature set outside the traditional-storage-box

        * and OTOH it acts as a barrier to Object Storage adoption or wholesale migration to it.

        * the classic 2-edged sword…

# From an Application Developers perspective…

* Object storage can be accessed directly from within an application

* Apart from a functioning network stack, there is no reliance on the host to provide a networked block-device or filesystem

* this means that application developers do not have to be OS administrators, and barely have to communicate with them!

# From a Storage Vendor’s perspective…

OK, so we learned above:

* Object Storage presents a standard public front-facing protocol (including at least S3, in practical terms)

* but leaves the storage vendor a free hand to implement the data -at-rest, -protection, -distribution, -policy etc.

* Typically an Object Storage product will be logically distributed across multiple storage appliances (e.g. to achieve geographic distribution).

* While having those individual storage appliances employ in-box data-protection (e.g. via RAID) is one option, a common alternative is to use object-level erasure coding.

    * Note that this different to the block-level erasure coding (if which the Object Storage Server side has no knowledge or visibility) - although there are similarities, and hence the term erasure coding applying to both.

* Object-level erasure coding means that the Object Storage server-side software is performing the data-protection entirely and the hardware appliances can effectively be JBOD only.

* It allows the Object Storage to be fully aware of, and in full control of, the level of protection applied to each object, and to apply varying policies as per customer SLA - particularly useful in a public-cloud scenario.

Notwithstanding the previous description of Object Storage atop JBOD being an accepted architecture:

* there can still be value in deploying an Object Store atop an EC block-storage appliance

* effectively deferring much of the data-durability to that appliance.

* This may speed up the Object Storage overall, as it need not spend CPU cycles on applying the object-level erasure coding.

# Object Storage Use-cases

This is a very small sample of possible use-cases for Object Storage:

* Backup and archive

    * While latency is generally inferior to File/Block Storage appliances, the throughput can be comparable (via multiple/parallel appliances)

    * As Object Storage is primarily an API, Low-cost storage can be used for Data-At-Rest

    * Several Backup software vendors have adopted Object Storage (specifically S3) as a standard for backup repository data (think “tape replacement/alternative”)

* Mobile applications

    * The container/jail-like environments that mobile apps run in means that each App should be self-sufficient at reaching out directly to their relevant network services, including remote data and storage.

    * S3 is a completely user-space storage-access method so it suits these

* IoT (Internet of things)

    * much like the above use-case for mobile applications - IoT devices are specialised network-enabled appliances for which Object Storage is a good fit

* In reality many applications could be a good fit for Object Storage but they need to be designed & written explicitly to use it. And for those which have already been built to access storage thru more traditional methods, there likely needs to be a motivation to change, to justify the development investment.



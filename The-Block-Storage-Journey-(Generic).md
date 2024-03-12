- [Introduction](#introduction)
- [Local Block Storage](#local-block-storage)
- [Network Block Storage](#network-block-storage)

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

![image](https://github.com/eggzotic/storage_journeys/assets/24584418/68adb544-5a64-4d58-839a-158068cad80b)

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


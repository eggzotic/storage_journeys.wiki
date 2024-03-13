- [What is it?](#what-is-it)
  - [High-level Snapshot Methodologies](#high-level-snapshot-methodologies)
  - [Common Characteristics](#common-characteristics)
- [What else is it?](#what-else-is-it)
  - [Consistency Groups](#consistency-groups)
  - [Clones](#clones)
  - [Filesystem Consistent Snapshots](#filesystem-consistent-snapshots)
  - [Application Consistent Snapshots](#application-consistent-snapshots)
  - [Snapshot Offload (Cloud)](#snapshot-offload-cloud)
- [Why do it?](#why-do-it)
- [What are the Caveats \& Considerations?](#what-are-the-caveats--considerations)

# What is it?

A snapshot is a logical point-in-time (PiT) view/copy of a volume. Snapshot technology has been included in storage arrays, by multiple vendors, for 30+ years.

The diagram below is an attempt to depict:

* a regular/primary volume - that is read-write access

* and a snapshot of that volume at a PiT “time 1” - which will be read-only access

* how the snapshot is outwardly separate (the almost identical “disk” icons on the right-side)

* but is internally a mix of shared-blocks from the primary volume (blocks that have not changed since the snapshot was taken) and snapshot-only blocks (“originals” - in the state they were when the snapshot was taken, and for whom the primary-volume’s content has changed)

* in reference to the CoW vs RoW methodologies described further below, this diagram is…kind-of a hybrid (i.e. not faithfully one nor the other) as on the one-hand it depicts the snapshot being all within the single storage-pool (more RoW) but depicts the snapshot-only blocks as being grouped separately from the primary-blocks (more CoW). How’s that for sitting on the fence?

* that the snapshot is (by design, and by illustration) more light-weight than the primary-volume - e.g. it is read-only, and may have less metadata, and no dedicated physical data (initially)

![image](images/Basic%20Snapshot.drawio.png)

## High-level Snapshot Methodologies

There are 2 main schools of thought on *how* snapshots can/should work:

* CoW - Copy-on-Write:

    * after a snapshot is created, whenever a logical block in the snapshot is updated in the primary-volume, the **original block content is copied** aside to a dedicated snapshot-data location - and then the original block is updated in place

    * this is more performance-expensive - each first-primary-overwrite must be preceeded by a read & write to copy the in-snapshot data

    * but it does allow all snapshot-only data to be physically separated (e.g. onto a lower-tier/cost of disk) from primary-data

* RoW - Redirect-on-Write:

    * as above, when an in-snapshot logical block is updated in the original volume, **the block’s new data is redirected** to a new location within the volume-free-space, and associated block-maps are updated.

    * This is generally faster - fewer operations per-host-write

    * it also means that snapshot-data and primary-volume are physically intermixed on the same storage.

    * And any IO being performed on the snapshot-only data is competing directly with IO on the primary-data

    * this can create challenges for customers in storage-capacity-management. Over time, snapshots grow - until every block has been updated - this can become an expensive use of primary storage capacity.

Let’s try to visualize these:

![image](images/Snapshots%20ROW.drawio.png)

and

![image](images/Snapshots%20CoW.drawio.png)

## Common Characteristics

While each vendor tends to argue in favor of the method they’ve chosen to implement - the reality is that there are pros & cons to both - once again each use-case can suit one more than the other. Regardless of the method, snapshots should:

* be quick to create - a few seconds or less is the aim

    * and similarly to delete

* be able to co-exist in numbers - some implementations allow each primary volume to have up to 256 snapshots (and even up to 1024 snapshots)

* have an initial near-zero capacity-footprint - the emphasis is on “logical”-copy - not physical copy (for which replication is instead the solution)

* be promotable to (or already usable as) a read-only PiT copy of the original volume that can be presented to host(s) just like any regular volume.

* be promotable to a read-write clone, starting out as a PiT copy of the original volume - and presented to host(s) just like any regular volume (more on this in the following section)

* include management-related features that provide visibility to:

    * enumerate snapshots across all volumes

    * report used-capacity (physical), ideally visually to enable capacity management

* promotable to become the primary-volume content, or to put it another way: offer the ability to roll-back from the primary-volume content to a selected snapshot.

Handling/managing the extra metadata (& data!) that snapshots bring, creates a challenge at the array volume-management layer. Some vendors have developed their own filesystems specifically to enable agile handling of snapshots - since snapshots may be represented via inode-table copies + a distinction between a snapshot (read-only) and the primary-volume (read-write).

# What else is it?

Snapshots are (or can be) an enabling technology to the following:

* data-replication

* volume-cloning

* rapid-cloning

* devops pipelines - replacing data-copies with snapshot/cloning instead

* consistent-backup products or methodologies

## Consistency Groups

Taking a step back from the individual-volume-snapshot scenario - why not create PiT snapshots of several volumes - at the same PiT?

* taking snapshots of multiple volumes at a single point-in-time - useful for stateful-applications who spread their data across multiple volumes - so we can restore all the volumes to the same PiT to ensure Application consistency

* and similarly - achieve such multi-volume-consistency with replication-relationships

![image](images/Snapshot%20Consistency%20Group.drawio.png)

## Clones

Cloning has been briefly mentioned, but deserves more description:

* clones are logically fully-fledged volumes - read-write and presentable to hosts - behaving no different from any other volume - except pre-populated with content from the primary-volume at some PiT in the past

* they may not be physically separate - they may still share blocks with the primary-volume until such time as any host writes to a logical-block in either the primary-volume or the clone - then they diverge

* clones typically require more (or no-less, depending on the snapshot implementation detail) metadata than snapshots - essentially a clone must have everything host-facing needed to describe it that any other regular volume has.

    * e.g. some snapshots might exist for “internal only” purposes (e.g. as a source for replication) and so may not be as complete as a clone needs to be.

    * a snapshot has no concept of “free-space” or a free-map - as it is read-only from the beginning.

![image](images/Volume%20Clone.drawio.png)

## Filesystem Consistent Snapshots

Volume snapshots/clones of blocks, in isolated/uncoordinated situations, are often unusable from the hosts perspective - effectively the equivalent of presenting the host with a volume which is in the state it might have been if the host had crashed unexpectedly. Many times these could be inconsistent or unrecoverable - especially for highly stateful “applications” such as database engines.

Some vendors have addressed this situation by providing APIs and automation-flows that allow the host to initiate a storage-array-side snapshot, after deliberately putting the filesystem (effectively the volume-content) in a consistent, recoverable state. Then, on completion of the snapshot operation (expected to be very soon after - recall the snapshot common-characteristics from earlier), the host can resume using the primary-volume. This harnesses the best-of-both-worlds - the intelligent orchestration from the host-side and the speed & heavy-lifting from the array-side.

This type of value-add integration between host and array is considered very valuable to many Enterprise customers.

![image](images/FS%20Consistent%20Snapshot.drawio.png)

## Application Consistent Snapshots

This builds on the concept of the previous sub-section - using the ability of hosts to invoke APIs to coordinate volume-snapshots on the array-side with known/restorable state on the host-side. This could be used in devops pipelines (to reduce the amount of data-copying), and to provide restorable PiT backups.

## Snapshot Offload (Cloud)

Since snapshots can consume significant capacity, especially when retained for lengthy periods (e.g. when using them for archiving/backup-versioning), some vendors have introduced a feature to move snapshot-only-data off-box - e.g. to the Cloud. This is typically performed by including an S3 client in the Storage Array, along with some policy-engine that identifies and moves “cold” snapshot-only blocks to a Cloud bucket - and extending the snapshot block-map to reference the off-box location appropriately. The destination could be local (in-datacenter) or really to the public-cloud - accompanied by sufficient levels of encryption etc.

# Why do it?

Hmmm, I feel like this is answered this in the previous sections…!?

# What are the Caveats & Considerations?

Some of these have been touched on in the sections above:

* RoW can be expensive on capacity-consumption (& IO performance from competing snapshot/clone consumers)

* CoW can be expensive on IO performance (from the overhead of the extra read/write operations that must precede every write)

* snapshots introduce complexity for capacity-management

    * RoW - due to intermixing of primary- and snapshot-data

        * this can be mitigated by carefully designed, fine-grained and visual capacity-reporting tools in the Storage OS

    * CoW - due to sizing of the dedicated CoW pool

        * this can be mitigated by understanding the customers data-change rates


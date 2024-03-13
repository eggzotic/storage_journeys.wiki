- [Introduction](#introduction)
- [FC SAN Topology](#fc-san-topology)
- [Comparitive Concepts \& Terms](#comparitive-concepts--terms)

# Introduction

Just as iSCSI consists of SCSI cmds embedded within IP, a related concept is SCSI encapsulated with Fibre Channel - variously referred to as FCP (Fibre Channel Protocol), FC Storage, or simply FC.

FCP is mainstream among Enterprise customers. Media speeds have grown from 1 Gbps (c. 2000), doubling speed at each iteration/generation, up to 32 Gbps as-of ~2019 (which was my last hands-on experience with FCP).

Major FC switch vendors include Brocade (since acquired by Broadcom), and Cisco (i.e the Cisco MDS family of switches/directors).

Major HBA vendors consist of:

* Emulex (since acquired by Avago, and subsequently Broadcom),

* QLogic (since acquired by Cavium, and subsequently Marvell Technology Group)

# FC SAN Topology

Basic best-practise is a 2-independent-fabric, topology. This is similar to other types of SAN:

* except for the “independent” part - only the end-devices (targets, initiators) are connected to both fabrics.

* Switches within 1 fabric are completely unaware of the other fabric.

![image](images/FC%20Storage%20Topology.drawio.png)

# Comparitive Concepts & Terms

| Concept | iSCSI | FC |
| ------- | ----- | -- |
| target address | iQN | WWNN (World-wide-node-name) |
| individual connection point | Portal (target) | WWPN (World-wide-port-name) |
| Typical Security construct(s) | LUN-to-iQN | LUN-to-WWNN |
|                               | CHaP (Challenge handshake Protocol) | SiZ (Single initiator Zoning) |
| Path-count limiting | None! | selective LUN-to-WWPN zoning |
| HBA Address| MAC address | WWPN |
| Low-level/early boot discovery / topology updates | broadcast | RSCN |
| Limit impact of broadcast/RSCN | subnet-mask | zoning |
| Switch-port login | N/A | PLOGI |
| Fabric login | N/A | FLOGI |

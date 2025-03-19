MSTPD Wiki Home Page
====================
MSTPD is an open source user-space daemon licensed under GPLv2.

At the moment the latest version 0.04 is reported to be compliant with IXIA ANVL RSTP test suite, with the notable exception of looped-back BPDUs (see discussion on the matter [on the Implementation Features wiki page](ImplementationFeatures)).

**Important note!** MSTP part of the code is currently in experimental phase, so it should be mostly stable, but it can behave unexpectedly in corner cases. Be warry if using.

[Implementation Features](ImplementationFeatures)

Also MSTPD includes a number of useful features which are not defined in 802.1Q-2005 standard, but are found on many commercial switches. Namely:

 - BPDU Guard. Added in [commit 03122764](https://github.com/dtitech/mstpd/commit/0312276473f910a9ef0f5fb86f7836a9045aaed0). Thanks to Satish Ashok;
 - Bridge Assurance. Added in revision [commit 0709c951](https://github.com/dtitech/mstpd/commit/0709c951985b3bcc4b6a1983294d5214892bc8f4). Thanks to Satish Ashok;
    (WARNING: it might be dropped in the future and replaced by the AutoIsolate feature of 802.1Q-2011, see [this issue #2](https://github.com/mstpd/mstpd/issues/2))
 - Enhanced statistics: TX/RX BPDU/TCN counters, Forwarding/Blocking transitions counters, last 2 ports which caused topology change. Added in revision [commit 3aa21f44](https://github.com/dtitech/mstpd/commit/3aa21f44bc75865e5a9f5a07efe90f455d868422). Thanks to Satish Ashok.

Goals of the project
-------------------
 - Create reliable and well-tested MSTP code.
 - Get some user base - the more users of this code, the more test coverage is.
 - Replace rstpd.

Current state
-------------------

The daemon depends on the bridge Linux kernel code to gather basic info about bridge, such as bridge state (up/down, STP on/off), slave interfaces for the bridge and their state (up/down). Also daemon translates CIST states to the kernel bridge slaves, so mstpd in (r)stp mode can be used as replacement for the current rstpd (and even for the in-kernel stp!).

MSTP standard (802.1Q-2005) requires from the bridge to be heavily interconnected with the VLANs infrastructure, namely:

+ Support several (2 .. 65) independent FIDs (Forwarding Information Databases). Each VLAN belongs to the one of FIDs, and learning of the MAC addresses is done independently in the each FID (independent learning as opposed to shared learning in the current Linux bridges);
+ Support several (2 .. 65) Multiple Spanning Tree Instances. Each FID belongs to the one of MSTIs;
+ Support per-MSTI port states (Discarding / Learning / Forwarding) so that each bridge port can have different states for different MSTIs.

This is a big flaw in Linux. Actually, in Linux bridge code is totally independent from VLAN code and given wide deployment of the 802.1Q-2005 compatible bridges this is wrong approach. Bridge and VLAN code should be merged together.

Daemon is currently using Linux bridge per VLAN stp states, so MSTP is usable on software bridge and on Mellanox Spectrum based platforms with included kernel patches.

ACKNOWLEDGEMENTS
-------------------
Initial code was written by looking at (and shamelessly stealing some parts from):

+ rstpd by Srinivas Aji `<Aji_Srinivas ? emc DOT com>`
+ rstplib by Alex Rozin `<alexr ? nbase DOT co DOT il>` and Michael Rozhavsky `<mike ? nbase DOT co DOT il>`
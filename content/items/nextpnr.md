---
title: nextpnr
description: A vendor neutral, timing driven, FOSS FPGA place and route tool
authors: []
links:
  gh: YosysHQ/nextpnr
categories: [
  "Tools:PnRs"
]
tags: []
talk: 118
---

nextpnr supports the following devices, each through a project that documents the bitstream:

- Lattice iCE40 ([icestorm]({{< ref "/items/icestorm" >}} "icestorm")), ECP5 ([Project Trellis]({{< ref "/items/prjtrellis" >}} "Project Trellis")) and Nexus ([Project Oxide]({{< ref "/items/prjoxide" >}} "Project Oxide"))
- Gowin LittleBee and Aurora V ([Project Apicula](https://github.com/YosysHQ/apicula))
- NanoXplore NG-Ultra ([Project Beyond](https://github.com/YosysHQ-GmbH/prjbeyond-db))
- Cologne Chip GateMate ([Project Peppercorn](https://github.com/YosysHQ/prjpeppercorn))

Support for Cyclone V, for Lattice MachXO2, MachXO3 and MachXO3D, and for Xilinx 7-series is experimental. A generic
back-end is available for user-defined architectures, also experimental.

---
title: Project X-Ray
description: Xilinx 7-series FPGAs Bitstream Documentation (Reverse Engineered)
authors: []
links:
  gh: f4pga/prjxray
  docs: https://f4pga.readthedocs.io/projects/prjxray
categories: [
  "Tools:Bitgen"
]
tags: []
talk: 134
---

Project X-Ray finds the meaning of the bits by running many designs through Vivado and comparing the bitstreams.
The result is a [database](https://f4pga.github.io/prjxray-db/), and there are tools to convert between bitstreams and FASM.
[F4PGA]({{< ref "/items/f4pga" >}} "F4PGA") uses it for 7-series devices, and so does the experimental 7-series support of
[nextpnr]({{< ref "/items/nextpnr" >}} "nextpnr").

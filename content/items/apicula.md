---
title: Project Apicula
description: Documentation of the Gowin FPGA bitstream format.
authors: []
links:
  gh: YosysHQ/apicula
  docs: https://github.com/YosysHQ/apicula/wiki
categories: [
  "Tools:Bitgen"
]
tags: []
talk: 138
---

Project Apicula uses a combination of fuzzing and parsing of the vendor data files to find the meaning of all the bits in the bitstream.

Its Python tool `gowin_pack` turns the output of nextpnr into a bitstream, and `gowin_unpack` converts a bitstream back to Verilog.
[nextpnr]({{< ref "/items/nextpnr" >}} "nextpnr") uses it for Gowin LittleBee and Aurora V devices.

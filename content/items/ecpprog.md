---
title: ecpprog
description: Programmer for the Lattice ECP5 series, making use of FTDI based adaptors
authors: []
links:
  gh: gregdavill/ecpprog
categories: [
  "Tools:Programmers"
]
tags: []
talk: 166
---

ecpprog drives JTAG probes based on the FTDI FT232H, FT2232H and FT4232H, to program Lattice ECP5 and Nexus FPGAs. It
writes a bitstream or other data to the SPI flash through the JTAG link of the FPGA, and can read the IDCODE and the status
register of the device.

---
title: "NVC"
description: "A GPLv3 VHDL compiler and simulator implementing almost all of IEEE 1076-2008"
authors: []
links:
  gh: nickg/nvc
  docs: https://www.nickg.me.uk/nvc/manual.html
categories: [
  "Tools:Simulators"
]
tags: [
  "compiler",
  "simulator",
  "vhdl",
]
talk: 140
---

NVC compiles VHDL to native machine code with LLVM and runs the simulation. It supports almost all of VHDL-2008, except PSL;
support for VHDL-2019 and Verilog is experimental. It works with OSVVM, UVVM, VUnit and cocotb. NVC is not a synthesizer.

---
title: Universal Hardware Data Model (UHDM)
description: Data model for exchanging SystemVerilog and VHDL designs between tools
authors: []
links:
  gh: chipsalliance/UHDM
categories:
  - "Tools:Intermediate Representation"
tags: []
talk: 156
---

UHDM is a C++ implementation of the object model in the SystemVerilog standard, with the standard VPI interface on top. Most of
the code is generated from YAML descriptions of the objects. A design can be saved to disk, so that one tool parses it and another
one uses it.

[Surelog]({{< ref "/items/surelog" >}} "Surelog") writes UHDM, and [Yosys]({{< ref "/items/yosys" >}} "Yosys") can read it through
[uhdm2rtlil](https://github.com/chipsalliance/uhdm2rtlil). VHDL designs use the same model; that part is at the alpha stage.

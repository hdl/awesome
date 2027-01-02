---
title: Surelog
description: SystemVerilog and VHDL preprocessor, parser and elaborator, UHDM compiler
authors: []
links:
  gh: chipsalliance/Surelog
categories:
  - "Tools:Intermediate Representation"
tags: []
talk: 157
---

Surelog is a frontend that other tools can build on: it preprocesses, parses and elaborates a design and can save the result
as a [UHDM]({{< ref "/items/uhdm" >}} "UHDM") database. Linters, simulators and synthesis tools can link it as a library or read that
database. VHDL-2019 support is at the alpha stage.

[uhdm2rtlil](https://github.com/chipsalliance/uhdm2rtlil) uses it as a frontend for
[Yosys]({{< ref "/items/yosys" >}} "Yosys").

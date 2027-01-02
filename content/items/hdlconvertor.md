---
title: "hdlConvertor"
description: "System Verilog and VHDL parser, preprocessor and code generator for Python/C++ written"
authors: []
links:
  gh: Nic30/hdlConvertor
categories:
  - "Tools:Intermediate Representation"
tags: [
  "parser",
  "preprocessor",
  "vhdl",
  "systemverilog",
]
---

hdlConvertor parses VHDL up to 2008 and SystemVerilog up to 2017 with ANTLR4 grammars, and turns both into the same syntax
tree format, in C++ or Python.

A companion package, [hdlConvertorAst](https://github.com/Nic30/hdlConvertorAst), has the Python version of the tree and writes
it out as VHDL, SystemVerilog or JSON. Both are by the author of [HWToolkit]({{< ref "/items/hwtoolkit" >}} "HWToolkit").

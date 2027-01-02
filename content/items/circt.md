---
title: Circt
description: "Circuit IR Compilers and Tools"
links:
  web: https://circt.org/
  gh: llvm/circt
categories:
  - "Tools:Intermediate Representation"
licenses:
  - "Apache-2.0"
active:
  from: 2020
talk: 187
---

CIRCT applies MLIR and the LLVM development methodology to hardware design tools. Its `firtool` turns FIRRTL into
Verilog, and [Chisel]({{< ref "/items/chisel" >}} "Chisel") compiles its designs through it. Other tools in the repository include
`circt-verilog`, a Verilog and SystemVerilog frontend, and `arcilator`, an experimental simulator.

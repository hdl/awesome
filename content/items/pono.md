---
title: Pono
description: An SMT-based model checker built on smt-switch.
authors: []
links:
  gh: stanford-centaur/pono
categories: [
  "Tools:Verification"
]
tags: [
  "verification",
  "formal",
]
---

*"Pono is a performant, adaptable, and extensible SMT-based model checker implemented in C++. It was developed as the next generation of CoSA and thus was originally named cosa2."*

<!--more-->

Pono reads designs in the BTOR2 format, which [Yosys]({{< ref "/items/yosys" >}} "Yosys") can write from Verilog. [SymbiYosys]({{< ref "/items/symbiyosys" >}} "SymbiYosys")
can run it with the engine `btor pono`.

---
title: Calyx
description: "Intermediate language and infrastructure for Hardware Accelerator Generators"
links:
  web: https://calyxir.org/
  docs: https://docs.calyxir.org/
  gh: calyxir/calyx
categories: [
  "Tools:Intermediate Representation",
]
licenses:
  - "MIT"
active:
  from: 2019
talk: 186
---

Calyx is for people who write compilers that generate accelerators. A frontend such as [Dahlia](https://capra.cs.cornell.edu/dahlia/)
produces Calyx code, and the Calyx compiler optimizes it and lowers it to Verilog or
[CIRCT]({{< ref "/items/circt" >}} "CIRCT"), which has a Calyx dialect.

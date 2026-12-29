---
title: "Axiom"
description: "Mutation testing for cocotb testbenches: plants small faults in a Verilog module and lists the ones the tests miss"
authors:
  - "Meet Bhadra"
links:
  gh: "meetbhadra701-cloud/Axiom"
categories: [
  "Tools",
  "Tools:Verification"
]
tags: [
  "verification",
  "verilog",
  "testing",
  "python",
  "yosys"
]
licenses: [
  "Apache-2.0"
]
active:
  from: 2026
---

*"Axiom plants one-line faults in a Verilog module, reruns its cocotb tests on each one, and lists the faults that got through. Yosys sets aside faults that it can prove harmless, and each remaining miss comes with a short run of inputs that shows it, where one is found."*

- Written In: Python
- Requires: cocotb 2, Icarus Verilog and Yosys

---
title: HWToolkit (hwt)
description: "VHDL/Verilog/SystemC code generator and simulator API written in Python/C++"
links:
  gh: Nic30/hwt
  docs: https://hwtoolkit.readthedocs.io/
categories:
  - "Tools:Intermediate Representation"
licenses:
  - "MIT"
active:
  from: 2015
talk: 191
---

HWT is a Python library for building hardware designs out of Python objects. There is no separate
compiler to run: `to_rtl` exports a design as VHDL, Verilog or SystemC. Internally it is kept as a netlist of statements and signals,
which can be inspected and modified from Python.

It also has a simulator API for tests written in Python. [hwtLib](https://github.com/Nic30/hwtLib) has common interfaces,
components and examples.

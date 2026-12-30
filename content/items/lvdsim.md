---
title: "lvdSim"
description: "VHDL and Verilog simulator with a desktop GUI for Windows and Linux, based on a fork of NVC"
authors:
  - "Giorgio Delmondo"
links:
  gh: giorgiodelmondo/lvdSim
categories: [
  "Tools",
  "Tools:Simulators",
  "Tools:Waveform Viewer"
]
tags: [
  "simulator",
  "waveform",
  "debugger",
  "vhdl",
  "verilog",
  "systemverilog"
]
licenses: [
  "GPL-3.0-or-later"
]
active:
  from: 2026
---

lvdSim is a desktop front end for HDL simulation: waveform viewer, source level debugger, memory viewer and Tcl console. It accepts `vlib`, `vcom`, `vlog` and `vsim` commands. The simulation kernel is a fork of [NVC]({{< ref "/items/nvc" >}} "nvc"), extended mainly for Verilog and SystemVerilog.
<!--more-->
SystemVerilog support covers RTL and simple testbenches. Classes are experimental and UVM is not supported.

## References

- [Releases](https://github.com/giorgiodelmondo/lvdSim/releases)
- [Verilog and SystemVerilog coverage](https://github.com/giorgiodelmondo/lvdSim/blob/main/docs/verilog-coverage.md)

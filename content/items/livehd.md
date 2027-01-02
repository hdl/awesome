---
title: LiveHD
description: "A productive infrastructure for Synthesis and Simulation"
links:
  gh: masc-ucsc/livehd
  docs: https://masc-ucsc.github.io/docs/livehd/00-intro/
categories:
  - "Tools:Intermediate Representation"
licenses:
  - "BSD-3-Clause"
active:
  from: 2018
talk: 188
---

LiveHD is a compiler and development flow for Pyrope and Verilog/SystemVerilog. "Live" stands for the goal of having
synthesis and simulation results a few seconds after a small change in the design.

It has two intermediate representations: LNAST, a language-neutral tree, and LGraph, the graph used for synthesis and
simulation. The project calls itself beta, and its API can still change.

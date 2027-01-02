---
title: Boolector
description: A Satisfiability Modulo Theories (SMT) solver for the theories of fixed-size bit-vectors, arrays and uninterpreted functions
authors: []
links:
  web: https://boolector.github.io/
  gh: Boolector/boolector
  docs: https://boolector.github.io/docs/
categories: [
  "Tools:Verification"
]
tags: [
  "formal",
  "smt",
]
talk: 160
---

Boolector reads SMT-LIB and has C and Python APIs. It comes with BtorMC, a model checker for designs in the BTOR2 format.
[SymbiYosys]({{< ref "/items/symbiyosys" >}} "SymbiYosys") can use both, as `smtbmc boolector` and `btor btormc`. The
repository of Boolector is archived, and its successor is [Bitwuzla](https://bitwuzla.github.io/).

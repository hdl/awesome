---
title: Low Level Hardware Description (LLHD)
description: "A foundation for building hardware design tools"
links:
  gh: fabianschuiki/llhd
  docs: https://docs.rs/llhd/
categories:
  - "Tools:Intermediate Representation"
licenses:
  - "Apache-2.0"
active:
  from: 2017
talk: 190
---

LLHD is an intermediate representation that sits between the input languages and tools such as simulators and
synthesizers. The repository has a Rust library and command line tools; the ideas are described in a [paper](https://arxiv.org/abs/2004.03494) from 2020.

The last commit is from March 2022. CIRCT has an LLHD dialect, and the repository gives CIRCT as its homepage.

References:

- [Circt]({{< ref "/items/circt" >}} "Circt")

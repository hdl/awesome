---
title: Kactus2
description: "A graphical EDA tool based on the IP-XACT standard"
links:
  gh: kactus2/kactus2dev
  web: https://research.tuni.fi/system-on-chip/tools/
categories:
  - "Tools:Intermediate Representation"
licenses:
  - "GPL-2.0"
active:
  from: 2012
talk: 194
---

Kactus2 is used to package IP cores as IP-XACT components and to connect them into hierarchical designs, including memory maps
and address spaces. Generator plugins write the HDL that wires the components together. It supports the 2014 and 2022 versions of
IEEE 1685, and existing IP can be imported.

It does not generate behavioral logic, and it does not do synthesis or simulation. Example components are in the
[IP-XACT example library](https://github.com/kactus2/ipxactexamplelib).

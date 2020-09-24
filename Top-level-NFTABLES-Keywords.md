To start the whole Vim syntax design, we will require all top-level keywords.  

SOURCE
======
All keywords (and its next keyword) can be found in `src/parser_bison.y`.  

GRAPHING
========
Command `bison -g` can generate a DOT-formatted graph file.  The whole graph is 780K dot-line, 48MB PNG, 12MB GIF, and 900KB SVG; the dot, pydot, python-graph and python-image all failed to produce a usable image.

[[images/top-level-grainy.png \| height=240px]]

What does work is [GIMP](https://gimp.org) using 44cm wide, 443cm height @ 10,000 pixel/cm:


START AT TOP-LEVEL
===============
Since `nftables` makes uses of optional '`add`' and '`table`', some flattening of the bison-parser.c
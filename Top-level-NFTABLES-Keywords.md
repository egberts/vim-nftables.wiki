To start the whole Vim syntax design, we will require all top-level keywords.  

SOURCE
======
All keywords (and its next keyword) can be found in `src/parser_bison.y`.  

GRAPHING
========
Command `bison -g` can generate a DOT-formatted graph file.  The whole graph is 780K dot-line, 48MB PNG, 12MB GIF, and 900KB SVG; result image is 1,000cm x 4,000cm @ 10,000 pixel/cm; the pydot, python-graph and python-image all failed to produce a useable image:

(insert dot-grainy.png here)

This large dot file is not viewable with today's tool except for [GIMP](https://gimp.org).

START AT TOP-LEVEL
===============
Since `nftables` makes uses of optional '`add`' and '`table`', some flattening of the bison-parser.c
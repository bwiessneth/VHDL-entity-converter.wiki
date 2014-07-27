# Overview
AVENTR was developed as a tool to simplify the process of documenting VHDL projects.
This tool parses your VHDL source for entity declaration and transforms this information into various output formats.

## What AVENTR can do
* Generate schematic symbols from VHDL entity declarations in the following formats
 * FODG (open document drawing)
 * PNG
 * SVG
* Generate Markdown table code
* Generate DokuWiki table markup code
* Generate LaTeX table code

## What AVENTR can't do
* Generate a RTL view of a entity's inner structure
* Verify your vhdl source. If there are errors in it chances are high that VOG won't produce output

# Tech specs
AVENTR is written in C++ and runs on Linux and Windows plattforms.
See the [[Documentation|Documentation]] for further information.
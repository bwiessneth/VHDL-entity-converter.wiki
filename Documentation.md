# User documentation
## Build VEC
You can build VEC from the latest source files with the provided Makefile.

    git clone https://github.com/bwiessneth/VHDL-entity-converter.git
    cd VHDL-entity-converter
    make

## Configuration
VEC gives you the ability to tune it to match your needs. You can adjust the visual appearance of generated schematic symbols, table formatting, etc.

The configuration of VEC's output happens via the ```vec.conf``` file and has to be in the following format ```keyword=value```.  
If a line starts with ```#``` it's treated as a comment and is not processed.

The configuration file has to be in the same directory as the VEC binary.

All keys are named in a way so that their function is as distinct as possible.
For further explanation see [[Configuration|Configuration]]

## Command line parameters
tbd

# Technical documentation
tbd

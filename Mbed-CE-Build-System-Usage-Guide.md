Work in progress!  This page will document how to use the Mbed CE CMake build system.

## Command-Line Options
The options in this section are passed as options to CMake, in the form `-DOPTION=VALUE` (or, in VS Code, through cmake-variants.yaml).

#### Memory Map Printout
These options control the memory map summary that is displayed when an executable is linked.

> MBED_MEMAP_DEPTH 

This option sets the number of levels deep that the memory mapper will traverse into directories and library files.  The default is 2, increase it to see a more detailed breakdown of where memory is used in your code.

> MBED_MEMAP_CREATE_JSON 

Set this to TRUE to generate a JSON memory map report alongside the .map file for an executable.

> MBED_MEMAP_CREATE_HTML

Set this to TRUE to generate an HTML memory map (containing an interactive chart of where memory is used) alongside the .map file for an executable.
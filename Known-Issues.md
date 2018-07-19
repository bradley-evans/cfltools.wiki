This page tracks large, overarching issues regarding my development philosophy with this project. I am reserving the issue tracker for specific issues within the project that result in actual errors or erroneous output.

# Design Patterns #

The eventual intent of this project is to get to a dual-mode GUI and CLI tool. To do this, the functions inside of each program need to be written better. Right now, functions are very closed in and behave more like subprograms than functions. Not many of the functions return anything. They're given some input and generate the output, right there. What needs to eventually happen, especially inside of modules like `getuniqueip`, is that I need to be returning a list and formatting the output by way of a output-generating function. That way, the functions held within these modules can be invoked by either a terminal command or a GUI event, and the output can be piped to whichever decorators require it.

# Nitpicky UI Stuff #

### Bash Completion ###

On OSX, bash completion must be installed per the guide found [here](http://davidalger.com/development/bash-completion-on-os-x-with-brew/).
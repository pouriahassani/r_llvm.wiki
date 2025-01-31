# Cmake basic syntaxes
The main file is `CMakeLists.txt` and the command will got There.
## How to generate the makefiles:
- Generate the makefiles with `cmake -S (where the CMakeLists.txt is) -B (where the build directory is)`
## Create executable
- `cmake_minimum_required(VERSION 3.10)`: set the minimum requirement of cmake version 
- `project(tutorial1)`: name of the whole project
- `add_executable(<name> <sources>)`: Add an executable target called <name> to be built from the source files listed in the command invocation. `<name>` has to be globally unique


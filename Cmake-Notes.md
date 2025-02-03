# Cmake basic syntaxes
The main file is `CMakeLists.txt` and the command will got There.
## How to generate the makefiles:
- Generate the makefiles with `cmake -S (where the CMakeLists.txt is) -B (where the build directory is)`
## Create executable
- `cmake_minimum_required(VERSION 3.10)`: set the minimum requirement of cmake version 
***

- `project(tutorial1)`: name of the whole project
***

- `add_executable(<name> <sources>)`: Add an executable target called <name> to be built from the source files listed in the command invocation. `<name>` has to be globally unique
***
## Create Library
- `add_library(lib_name <type> <EXCLUDE_FROM_ALL> sources)`: Create a library from the sources. `type` is `STATIC` or `SHARED` or `MODULE`. 
1. If not mentioned it will be decided based on the `BUILD_SHARED_LIBS` variable. 
1. `EXCLUDE_FROM_ALL` will say the target of this library will not be built with all other targets and it has to be specifically called to be built. Usage: `EXCLUDE_FROM_ALL=FALSE` 
***

- `set_target_properties(<targets> ...
                      PROPERTIES [<prop1> <value1>]
                      [<prop2> <value2>] ...)`: For the listed targets set some properties. So the `PROPERTIES` is keyword then the `<prop1>` is the first property that we want to set. We set this property to have value `<value1>`. `<prop2>` will have value `<value2>` and so on so forth. 
1. For example, we want to build a library and set its header file to be a file we have written. We do like following `-->` `set_target_properties(mylib PROPERTIES PUBLIC_HEADER mylib.h)`. This will set the public header of the mylib library to be mylib.h in current directory.

***
## Installation
 The installation will put the executable in /user/bin to be found without setting the path. Also we can set the library headers location as well.
- `install(Target ...)`: We install the target and it we can set the location of the binary. 
1. Example for a library: `install(TARGETS mylib LIBRARY DESTINATION lib PUBLIC_HEADER DESTINATION include )`: This will put the mylib binary in `/usr/local/lib` and puts the header in `/usr/local/include`. The `LIBRARY` is used for SHARED library. For static library use `ARCHIVE LIBRARY`

***
## Header files location
 Define the header file location for the the targets
- `target_include_directories(Target <type> locations)`: Tells cmake where to find the header file for the target `Target`. `type` can be `PUBLIC` or `PRIVATE`. `PUBLIC` is the header belongs to a library that needs to be link and `PRIVATE` if header files are only needed for the current target and are not going to be exposed to other targets.



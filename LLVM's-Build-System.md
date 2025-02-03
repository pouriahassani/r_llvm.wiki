### Add a new library
* In a CMakeLists.txt instead of `add_library` use the following:
`add_llvm_component_library(LLVMFancy OptFancyOpt.cpp)`:`LLVMFancyOpt` is the final library name and `FancyOpt.cpp` is the source file
* To link the library to some targets usethe following:
 ```
add_llvm_component_library(LLVMFancyOpt
FancyOpt.cpp
LINK_COMPONENTS
Analysis ScalarOpts)
```
This will link the `LLVMFancyOpt` to the targets `Analysis` and `ScalarOpts`
* Alternatively, you can do the same thing with the `LLVM_LINK_COMPONENTS` variable,
which is defined before the function call:
```
set(LLVM_LINK_COMPONENTS
Analysis ScalarOpts)
add_llvm_component_library(LLVMFancyOpt
FancyOpt.cpp)
```
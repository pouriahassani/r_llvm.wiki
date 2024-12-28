## **Installation of LLVM from  source code**
### Overview
- The following instructions are for installing llvm from the source code in the Ubuntu system. It provides a guide for both simple and costume installations<a href="#ref1" id="ref1"><sup style="font-size: 10%;">[1]</sup></a>.
- **Source code**: 
  - The source code is available on the following link: [LLVM Repo](https://github.com/llvm/llvm-project.git)
  - The default branch should run without error. But if you are working with a specific version, clone the corresponding branch with the following command:  
`git clone -b release/10.x https://github.com/llvm/llvm-project`
### Installation
- **Installation of everything using `cmake`:**
  - Here we will install the whole toolchain for all the source languages and target machine ISAs. Later we will try to install what we actually need.
  - First, you need to create a build Directory to invoke the CMake: `mkdir .build_dir`  
    - All the building files will also be placed here: `cd .build_dir`
  - Simple Installation:  
    `cmake -DCMAKE_BUILD_TYPE=Release -G "Ninja" ../llvm`  
    `make all`

- **More customized installation**
  - To speed things up we can use `Ninja` instead of `GNU Make` which is significantly faster:  
    `sudo apt install ninja-build`  
    `cmake -G "Ninja" ../llvm`   
    `ninja all` 


  - **Choosing the right build type:**
LLVM uses several predefined build types provided by CMake. The most common types
among them are as follows:
    - **Release**: This is the default build type if you didn't specify any. It will adopt
the highest optimization level (usually -O3) and eliminate most of the debug
information. Usually, this build type will make the building speed slightly slower.
    - **Debug**: This build type will compile without any optimization applied (that is, -O0).
It preserves all the debug information. Note that this will generate a huge number
of artifacts and usually take up ~20 GB of space, so please be sure you have enough
storage space when using this build type. This will usually make the building speed
slightly faster since no optimization is being performed.
    - **RelWithDebInfo**: This build type applies as much compiler optimization as
possible (usually -O2) and preserves all the debug information. This is an option
balanced between space consumption, runtime speed, and debuggability.
    - You can choose one of them using the CMAKE_BUILD_TYPE CMake variable. For example, to use the `RelWithDebInfo` type, you can use the following CMake argument:  `-DCMAKE_BUILD_TYPE=RelWithDebInfo`

  - **Avoiding building all targets**: You can select a subset of targets to
build using the `LLVM_TARGETS_TO_BUILD` CMake argument. Example:  
  `-DLLVM_TARGETS_TO_BUILD="X86"`

  - **Building as shared libraries**: Each llvm component, i.e., code generation, etc., is built as a static library. This can be changed to be linked as a dynamic library using `BUILD_SHARED_LIBS` CMake argument:  
  `-DBUILD_SHARED_LIBS=ON`

  - **Splitting the debug info**: The build system in LLVM allows us to split debug information into separate files from the original object files, which avoids unnecessary duplicates being created and saves lots of disk space, using `LLVM_USE_SPLIT_DWARF`:  
  `-DLLVM_USE_SPLIT_DWARF=ON`
## References

<a id="ref1" href="#ref1">[1]</a>: Packt Publishing. "LLVM Techniques, Tips, and Best Practices: Clang and Middle-End Libraries." *GitHub*, https://github.com/PacktPublishing/LLVM-Techniques-Tips-and-Best-Practices-Clang-and-Middle-End-Libraries.git. Accessed 28 Dec. 2024.

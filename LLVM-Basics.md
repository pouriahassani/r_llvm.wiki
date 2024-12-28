## **Installation of LLVM from  source code**
- **Source code**: 
  - The source code is available on the following link: [LLVM Repo](https://github.com/llvm/llvm-project.git)
  - The default branch should run without error. But if you are working with a specific version, clone the corresponding branch with the following command:  
`git clone -b release/10.x https://github.com/llvm/llvm-project`
- **Installation of everything using `cmake`:**
  - Here we will install the whole toolchain for all the source languages and target machine ISAs. Later we will try to install what we actually need.
  - First, you need to create a build Directory to invoke the CMake: `mkdir .build_dir`  
    - All the building files will also be placed here: `cd .build_dir`
  - Simple Installation:  
    `cmake -DCMAKE_BUILD_TYPE=Release -G "Ninja" ../llvm`  
    `make all`

- **More customized installation**
  - To speed things up we can use `Ninja` instead of `GNU Make` which is somehow faster:  
    `sudo apt install ninja-build`  
    `cmake -G "Ninja" ../llvm`   
    `ninja all` 



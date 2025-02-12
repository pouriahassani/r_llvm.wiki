## llc  
**llc** is used to generate object files or assembly code from **_.ll_** files. **Example**:  
`llc -filetype=obj -march=riscv32 -mattr=+m -O0 output.ll -o output.o`

## clang  
llvm frontend for c and c++. You can use it to generate _**.ll**_ files or it can also generate object files (internally using other tools). **Example**  
` clang -S -emit-llvm input.c -o output.ll`

## ld.lld
linker. **Example**:  
 `ld.lld ./appTest/input.o -o ./appTest/output_binary --rtlib=compiler-rt`

## Compiler Writer SDK

This page will help compiler writers to implement the compiler for their languages. For example, using this HSA SDK a new compiler for C++AMP can be written. AMD has given a basic LLVM-HSAIL code generator for this purpose. The compiler writer can use this LLVM based code generator to build the complete compiler. Please note that this is just for HSA accelerator device only. 

This may need a front-end which generates the LLVM from the source language. The host compiler could be any native compiler which take link the HSA RT libraries given in the HSA Foundation GITHUB.
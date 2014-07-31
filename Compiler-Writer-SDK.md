## Compiler Writer SDK

Using the information on this page, compiler writers can implement a compiler for their languages. They can, for example, write a new compiler for C++AMP by using the HSA SDK as reference. 

To enable compiler writers to build a compiler, AMD provides a basic LLVM-HSAIL code generator. 

**Note:** This information is relevant to only HSA accelerator devices.

You might require a front-end that generates the LLVM from the source language. The host compiler could be any native compiler that links the HSA RT libraries provided in the HSA Foundation GITHUB.
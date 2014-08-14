_**Driver Software (for AMD Kaveri APU)**_
* [HSA Kernel Drivers](https://github.com/HSAFoundation/HSA-Drivers-Linux-AMD)
* [HSA Runtime](https://github.com/HSAFoundation/HSAIL-Runtime-AMD)

_**LLVM->HSAIL Reference Compiler**_  
HSAIL code generator for the popular LLVM compiler infrastructure.  Two compiler versions are available:

* [Development] (https://github.com/HSAFoundation/HSAIL-HLC-Development) : The Development version contains a lightweight patch set for the LLVM Compiler, including all source code.
* [Stable] (https://github.com/HSAFoundation/HSAIL-HLC-Stable) :  The Stable version includes optimizations, atomics, and is provided in binary form. 

_**Tools**_
* [HSAIL Assembler / Disassembler] (TBD) : Assemble HSAIL text to HSAIL binary ("BRIG") or visa-versa.  Also includes library for compilers to create and manipulate HSAIL instructions.
* [OKRA Runtime Layer](https://github.com/HSAFoundation/Okra-Interface-to-HSA-Device) : Approachable runtime layer built on top of HSA Foundation Runtime.

_**Programming Languages**_
* [C++ and C++AMP](https://bitbucket.org/multicoreware/cppamp-driver-ng/wiki/Home) : Single-source C++ compilers that generate and execute HSAIL.
* [CLOC](https://github.com/HSAFoundation/CLOC) : CL Offline Compiler.  Compile CL kernels to HSAIL.

_**Programming Languages - Under Development**_


_**Simulator**_
* [HSA Simulator](https://github.com/HSAFoundation/HSAIL-Instruction-Set-Simulator) _[Note: Simulator update to 1.0P versions of specification is in-progress.]_

_**HSA Foundation Specifications**_
* <http://www.hsafoundation.com/standards/>

_***Presentations and Whitepapers***_
* [ISCA Tutorial on HSA] (http://www.hsafoundation.com/isca-2014-tutorial-2/)
* [Slideshare with many public HSA-related presentations] (http://www.slideshare.net/hsafoundation)

_**Driver Software (for AMD Kaveri APU)**_
* [HSA Kernel Drivers](https://github.com/HSAFoundation/HSA-Drivers-Linux-AMD)
* [HSA Runtime](https://github.com/HSAFoundation/HSA-Runtime-AMD)

_**LLVM->HSAIL Reference Compiler**_  
HSAIL code generators for the popular LLVM compiler infrastructure.  Two compiler versions are available:

* [HSAIL-HLC-Development] (https://github.com/HSAFoundation/HSAIL-HLC-Development) : LLVM-based high-level compiler (HLC) that generates HSAIL.  The Development version contains a lightweight patch set for the LLVM Compiler, including all source code.  This is recommended for developers who are adding HSAIL support to an existing programming language.
* [HSAIL-HLC-Stable] (https://github.com/HSAFoundation/HSAIL-HLC-Stable) :  LLVM-based high-level-compiler (HLC) that generates HSAIL.  The Stable version includes optimizations and atomics, and is provided in binary form. This is recommended for programmers using C++AMP or CLOC who want to generate high-quality HSAIL code.

_**Tools**_
* [HSAIL Assembler / Disassembler] (https://github.com/HSAFoundation/HSAIL-Tools) : Assemble HSAIL text to HSAIL binary ("BRIG") or vice-versa.  Also includes a library for compilers to create and manipulate HSAIL instructions.
* [OKRA Runtime Layer](https://github.com/HSAFoundation/Okra-Interface-to-HSA-Device) : Approachable runtime layer built on top of HSA Foundation Runtime.

_**Programming Languages**_
* [C++ and C++AMP](https://bitbucket.org/multicoreware/cppamp-driver-ng/wiki/Home) : Single-source C++ compilers that generate and execute HSAIL.
* [CLOC](https://github.com/HSAFoundation/CLOC) : CL Offline Compiler.  Compile CL kernels to HSAIL.
* [Java / Aparapi] (https://code.google.com/p/aparapi/wiki/SettingUpLinuxHSAMachineForAparapi) : Allows programs written in Java to be accelerated on the GPU.  Aparapi is a Java library that converts Java bytecode to HSAIL. Aparapi enablement on HSA is on-going.
* [Java / Sumatra] (https://wiki.openjdk.java.net/display/Sumatra/Main) :  Allows programs written in Java to be accelerated on the GPU. Sumatra is a modified JVM which generates HSAIL. Sumatra enablement on HSA is on-going.
* OpenMP : Initial GCC-based compiler for generating HSAIL for loops marked with OpenMP pragmas.

_**Simulator**_
* [HSA Simulator](https://github.com/HSAFoundation/HSAIL-Instruction-Set-Simulator) : A software simulator for HSA virtual machine that can run on any x86 CPU platform.  _[Note: Simulator update to 1.0P versions of specification is in-progress.]_

# HSA Runtime, Compiler, and Tools Project 

### Introduction

The HSA (Heterogeneous System Architecture) Foundation is a not-for-profit consortium of hardware and software vendors, IP providers, and academic institutions that is redefining how the system architecture can integrate CPUs, GPUs, DSPs, and accelerators to dramatically ease programming on heterogeneous computing devices.
The group is building a heterogeneous compute software ecosystem built on open, royalty-free industry standards and open-source software.

### Specifications:
The HSA Foundation recently ratified and released 3 specifications:

1. **HSA Platform System Architecture Specification**: Defines the requirements for shared virtual memory, platform coherency, signaling, queuing mechanics and packet formats, context switching, and the HSA memory model.
2. **HSA Programmer’s Reference Manual**: Contains the HSAIL Virtual ISA and Programming Model, Compiler Writer’s Guide, and **BRIG** (the "HSAIL" compiler intermediate language) object format. 
3. **HSA Runtime Programmer’s Reference Manual**: Defines the APIs in the HSA Runtime used for tasks cuh as initialization and device discovery, queue creation, and memory management.
These specifications are at the "1.0 Provisional" Level and are available from the HSA Foundation web site here (http://www.hsafoundation.com/standards/)

### Initial Implementation
The project provides an initial implementation of the HSA specifications on the AMD "Kaveri" silicon.  The implementation includes a Linux kernel and associated kernel-level drivers, the HSA runtime, and the HSAIL finalizer.  The project includes a reference LLVM-based compiler which generates HSAIL and can extended to add additional languages that support HSAIL-based compute.  The project also includes tools for assembling and disassembling HSAIL and for compiling OpenCL kernels into HSAIL.  Finally, the project includes an approachable runtime layer called "OKRA" designed to minimize the time required to get started with HSA.

### Who should use this project?
The project is aimed at:
* Compiler and language developers who want to add parallel acceleration to a high-level language.
* Programmers who want to leverage features of HSA such as shared-virtual-memory, platform atomics, user-level queues, and signals.

### Next steps:
For an overall view of the different components of the project, see the list [here] (https://github.com/HSAFoundation/HSA-docs/wiki/Bill-of-Materials).

For information regarding target platforms and installation instructions for the HSA drivers and user-mode libraries, see ["HSA Platforms & Installation"](https://github.com/HSAFoundation/HSA-docs/wiki/HSA-Platforms-&-Installation).

Compiler and programming language developers should investigate the [HSAIL Compiler Writers SDK] (https://github.com/HSAFoundation/HSA-Docs-AMD/wiki/Compiler-Writer-SDK).

Programmers interested in developing code that uses HSA features should investigate these projects:  
* [C++ and C++AMP Project] (https://bitbucket.org/multicoreware/cppamp-driver-ng/wiki/Home)
* [CL Offline Compiler (CLOC) Project and examples](https://github.com/HSAFoundation/HSA-docs/wiki/CLOC-Compiler-and-Sample-SDK)
* [OKRA Runtime] (https://github.com/HSAFoundation/Okra-Interface-to-HSA-Device)
* [HSAIL Assembler and Disassembler] (https://github.com/HSAFoundation/HSAIL-Tools)




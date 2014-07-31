# HSA Runtime, Compiler, and Tools Project 

### Introduction

The HSA (Heterogeneous System Architecture) Foundation is a not-for-profit consortium of hardware and software vendors, IP providers, and academic institutions that is redefining how the system architecture can integrate CPUs, GPUs, DSPs, and accelerators to dramatically ease programming on heterogeneous computing devices.
The group is building a heterogeneous compute software ecosystem built on open, royalty-free industry standards and open-source software.

### Specifications:
The HSA Foundation recently ratified and released 3 specifications:

1. **HSA Platform System Architecture Specification**: Defines the requirements for shared virtual memory, platform coherency, signaling, queuing mechanics and packet formats, context switching, and the HSA memory model.
2. **HSA Programmer’s Reference Manual: HSAIL Virtual ISA and Programming Model, Compiler Writer’s Guide, and Object Format (BRIG)**: Defines the "HSAIL" compiler intermediate language. 
3. **HSA Runtime Programmer’s Reference Manual**: Defines the APIs in the HSA Runtime used for initialization and device discovery, queue creation, memory management, and more.
All specifications are at the "1.0 Provisional" Level and are available from the HSA Foundation web site here (http://www.hsafoundation.com/standards/)

### Initial Implementation
This project provides an initial implementation of the HSA specifications, running on AMD "Kaveri" silicon.  The implementation includes a Linux kernel and associated kernel-level drivers, HSA runtime, and HSAIL finalizer.  Additionally the project includes a reference LLVM-based compiler which generates HSAIL, and can be used as a baseline implementation to add additional languages that support HSAIL-based compute.  Finally, this project includes tools for assembling/disassembling HSAIL, for compiling OpenCL kernels into HSAIL, and an approachable runtime layer called "OKRA" designed to minimize the time required to get started with HSA.

### Who should use this project?
The project is targeted towards:
* Compiler and language developers who want to add parallel acceleration to a high-level language.
* Programmers who want to leverage features of HSA such as shared-virtual-memory, platform atomics, user-level queues, and signals.

### Next steps:
For an overall view of the different components of the project, see the "Bill-of-Materials" here.

Compiler/Language developers should look here for the HSAIL Compiler Writers SDK here.

Programmers should look at the 
* [CL Offline Compiler (CLOC) Project and examples](https://github.com/HSAFoundation/HSA-docs/wiki/CLOC-Compiler-and-Sample-SDK)
* [Compiler Writer SDK](https://github.com/HSAFoundation/HSA-docs/wiki/Compiler-Writer-SDK)
* OKRA Runtime
* HSAIL Assembler and Disassembler



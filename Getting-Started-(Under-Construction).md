## Table of Contents
[Target Platforms] (#Target Platform)

[Setting up HSA Runtime] (#runtime)
## Target Platforms

Target versions should support AMD's HSA driver set and user-mode libraries, but have not been verified and are not officially supported. Extensive testing of the HSA software stack has been performed on the Tested Version.

<table>
<tr>
<td>Characteristic</td><td>Target Version</td><td>Tested Version</td><td>dmidecode key</td>
</tr>
<tr>
<td>Operating Systems</td><td>Ubuntu 14.04 (Trusty Tahr) & Fedora 21</td><td>Ubuntu 14.04 (Trusty Tahr) & Fedora 21</td><td></td>
</tr>
<tr>
<td>Mother board</td><td>Any ASUS A88X with FM2+ socket</td><td>ASUS A88X-PRO with FM2+ socket</td><td>baseboard-product-name</td>
</tr>
<tr>
<td>APU </td><td>Any AMD 7000 series APU</td><td> AMD A10-7850 APU with Radeon(TM) R7 Graphics</td><td>processor-version</td>
</tr>
<tr>
<td>System BIOS</td><td>Latest version available*</td><td> 0904 or greater</td><td>bios-version</td>
</tr>
</table>

*Note that some System BIOS versions may not support HSA topology information, and will not support HSA device detection.

Use the dmidecode command with the -s option and the appropriate key to determine the targeted platform characteristic. For example 'dmidecode -s bios-version' will display the current system bios.

In addition to the above requirements, no discrete GPU can be installed in the system.
# Installing Drivers and Runtime
## Setting up Ubuntu and HSA Linux driver
1. (VERY IMPORTANT) Uninstall AMD Catalyst Driver before doing any steps below! Not even OpenCL 2.0 driver from AMD (14.41)!
1. Make sure Ubuntu 14.04 64-bit version or above has been installed.
1. Follow the instructions at [https://github.com/HSAFoundation/HSA-Drivers-Linux-AMD] to install HSA Linux driver debian packages.
1. Invoke the command to configure kfd: echo "KERNEL==\"kfd\", MODE=\"0666\"" | sudo tee /etc/udev/rules.d/kfd.rules
1. Invoke the command to create the directory for HSA runtime libraries: sudo mkdir -p /opt/hsa/lib
1. (VERY IMPORTANT) Invoke the following command to install libhsakmt under /opt/hsa/lib: sudo cp kfd-0.9/libhsakmt/lnx64a/libhsakmt.so.1 /opt/hsa/lib
1. Reboot. Use "kfd_check_installation.sh" in HSA Linux driver to verify installation is correct. Sample output in a correct installation should be:

```
Kaveri detected:............................Yes
Kaveri type supported:......................Yes
Radeon module is loaded:....................Yes
KFD module is loaded:.......................Yes
AMD IOMMU V2 module is loaded:..............Yes
KFD device exists:..........................Yes
KFD device has correct permissions:.........Yes
Valid GPU ID is detected:...................Yes


Can run HSA.................................YES
```
<a name="runtime"/>
##Setting up HSA Runtime
1. Download HSA Runtime at: [https://github.com/HSAFoundation/HSA-Runtime-AMD]: `git clone https://github.com/HSAFoundation/HSA-Runtime-AMD.git`
1. For Ubuntu users : `cd HSA-Runtime-AMD/ubuntu; dpkg -i hsa-runtime_0.9_amd64.deb`
1. For Fedora users : `cd HSA-Runtime-AMD/fedora; rpm -i hsa-runtime-0.9-0.fc21.x86_64.rpm`
1. The libraries and header files should be installed in /opt/hsa/

### Running a Simple HSA Example
```
cd HSA-Runtime-AMD/sample
make all
export LD_LIBRARY_PATH=/opt/hsa/lib
./vector_copy
```
You should see
```
Initializing the hsa runtime succeeded.
Calling hsa_iterate_agents succeeded.
Checking if the GPU device is non-zero succeeded.
Querying the device name succeeded.
The device name is Spectre.
Querying the device maximum queue size succeeded.
The maximum queue size is 131072.
Creating the queue succeeded.
Creating the brig module from vector_copy.brig succeeded.
Creating the hsa program succeeded.
Adding the brig module to the program succeeded.
Finding the symbol offset for the kernel succeeded.
Finalizing the program succeeded.
Querying the kernel descriptor address succeeded.
Creating a HSA signal succeeded.
Registering argument memory for input parameter succeeded.
Registering argument memory for output parameter succeeded.
Finding a kernarg memory region succeeded.
Allocating kernel argument memory buffer succeeded.
Registering the argument buffer succeeded.
Dispatching the kernel succeeded.
Wating on the dispatch signal succeeded.
Passed validation.
Destroying the signal succeeded.
Destroying the program succeeded.
Destroying the queue succeeded.
Shutting down the runtime succeeded.
```
For more information, check out the instructions in https://github.com/HSAFoundation/HSA-Runtime-AMD

# Higher Level Languages
Currently, we support the compilation of OpenCL kernels to HSAIL and C++ AMP programs. This section covers the installation of OpenCL front-end, LLVMIR to HSAIL backend, HSAIL assembler and the C++ AMP compiler. 

## Installing the OpenCL compiler 
1. Download HSAIL Compiler Stable at: [https://github.com/HSAFoundation/HSAIL-HLC-Stable]: `git clone https://github.com/HSAFoundation/HSAIL-HLC-Stable.git`
1. Install it at /opt/amd. Invoke the following commands to install them: `sudo mkdir -p /opt/amd; sudo cp -R bin /opt/amd`
1. opt/amd/bin will contain the OpenCL front-end, LLVMIR to HSAIL backend and hsailasm (To assemble and disassemble HSAIL text).

```
The HSAIL-HLC-Stable generates code that is both AMD and OpenCL specific. The github project HSAIL-HLC-Development converts stock llvmir without any AMD or OpenCL metadata.
```

###Compile and install libHSAIL
libHSAIL is a library for parsing, assembling, and disassembling HSAIL. libHSAIL has no binary packages so you have to build it manually. Make sure you have the following packages installed beforehand:
* g++
* libstdc++-4.8-dev
* libdwarf-dev
* libelf-dev
* libtinfo-dev

1. Download libHSAIL at [https://github.com/HSAFoundation/HSAIL-Tools/]: `git clone https://github.com/HSAFoundation/HSAIL-Tools.git`
1. Follow the instructions at [https://github.com/HSAFoundation/HSAIL-Tools/] to build libHSAIL properly. You will need to download LLVM 3.2 and built it beforehand. Please notice it is NOT recommended to use LLVM 3.3 or above to build libHSAIL. Use the following commands to build libHSAIL and install libhsail : 
```
sudo apt-get install llvm
make -j LLVM_CONFIG=/usr/bin/llvm-config LLVM_BUILD=llvm32/build _OPT=1 _M64=1`
sudo cp libhsail.a /opt/hsa/lib
sudo cp libHSAIL/libHSAIL/*.h* /opt/hsa/include
sudo cp libHSAIL/libHSAIL/generated/*.h* /opt/hsa/include
```

## Compiling OpenCL Kernels using CLOC
1. Download the CLOC tool : `git clone https://github.com/HSAFoundation/CLOC`
1. `sudo cp CLOC/bin/* /opt/amd/bin`
1. `export PATH+=/opt/amd/bin`
1. Running vector_copy example -
```
cd CLOC/example/hsa
make all CFLAGS=-DDUMMY_ARGS=1
make test
```
1. Make sure to check out SNACK and okra examples in CLOC/examples

## Compiling C++ AMP Programs
The complete instructions are in [here](https://bitbucket.org/multicoreware/cppamp-driver-ng/wiki/HSA%20Support%20Status). 
## Target Platforms

Target versions should support AMD's HSA driver set and user-mode libraries, but have not been verified and are not officially supported. Extensive testing of the HSA software stack has been performed on the Tested Version.

<table>
<tr>
<td>Characteristic</td><td>Target Version</td><td>Tested Version</td><td>dmidecode key</td>
</tr>
<tr>
<td>Operating Systems</td><td>Ubuntu 14.04 (Trusty Tahr) & Fedora 21 (on specified releases)</td><td>Ubuntu 14.04 (Trusty Tahr) & Fedora 21 (on specified releases)</td><td></td>
</tr>
<tr>
<td>Mother board</td><td>Any supporting Kaveri or Carrizo chipsets</td><td>ASUS A88X-PRO with FM2+ socket (KV) LCL Series (CZ)</td><td>baseboard-product-name</td>
</tr>
<tr>
<td>APU </td><td>KV & CZ APUs</td><td> AMD A10-7850 APU (KV) & AMD FX-8800P (CZ), both with Radeon(TM) R7 Graphics </td><td>processor-version</td>
</tr>
<tr>
<td>System BIOS</td><td>Latest version available*</td><td> 0904 or greater (KV), 5.011 (CZ)</td><td>bios-version</td>
</tr>
</table>

*Note that some System BIOS versions may not support HSA topology information, and will not support HSA device detection.

Use the dmidecode command with the -s option and the appropriate key to determine the targeted platform characteristic. For example 'dmidecode -s bios-version' will display the current system bios.

In addition to the above requirements, no discrete GPU can be installed in the system.

## Application support

The HSA software stack supports 64 bit applications running on 64 bit versions of the targeted operating systems. The 32 bit runtime libraries are provided for experimentation, but are not supported.
 
## Installation Overview

Installation of the HSA software stack on a target platform consists of the following steps:

1. Check the target platform's characteristics to determine if the target platform is a valid HSA platform.
2. Enable IOMMU in the system BIOS settings. This can usually be found in the **Advanced\ CPU Configuration > IOMMU** field of the UEFI BIOS Utility.
3. Install and configure the kernel supporting the **Linux HSA drivers** and image, available in the [HSA-Drivers-Linux-AMD](https://github.com/HSAFoundation/HSA-Drivers-Linux-AMD) repository. Installation and configuration instructions can be found in the projects [README](https://github.com/HSAFoundation/HSA-Drivers-Linux-AMD#installing-and-configuring-the-kernel). Be sure to verify driver installation by running the kfd_check_installation.sh script, available in the package.
4. After rebooting the system, obtain the **HSA runtime** and header files from the [HSA-Runtime-AMD](https://github.com/HSAFoundation/HSA-Runtime-AMD.git) repository. Installation and configuration instructions can be found in the projects [README](https://github.com/HSAFoundation/HSA-Runtime-AMD#installing-and-configuring-the-hsa-runtime).
5. Verify the compatibility of the HSA Runtime and the HSA drivers by running the [vector-copy](https://github.com/HSAFoundation/HSA-Runtime-AMD#running-the-sample---vector_copy) sample provided with the HSA Runtime.
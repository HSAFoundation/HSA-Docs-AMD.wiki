## Target Platforms

The following platforms should support AMD's HSA software stack, but have not undergone platform verification.

<table>
<tr>
<td>Characteristic</td><td>Target Version</td><td>Tested Version</td><td>dmidecode key</td>
</tr>
<tr>
<td>Operating System</td><td>Ubuntu 14.04 (Trusty Tahr)</td><td>Ubuntu 14.04 (Trusty Tahr)</td><td></td>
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

Use the dmidecode command with the -s option and the key to determine the appropriate platform characteristic. For example 'dmidecode -s bios-version' will display the current system bios.

## Installation Overview

Before installation, please check the platform characteristics to determine if the target platform is a valid HSA platform.

## Installation FAQ
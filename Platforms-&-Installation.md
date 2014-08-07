## Target Platforms

The following platforms should support AMD's HSA software stack, but have not undergone platform verification.

<table>
<tr><td>Operating System:</td><td>Ubuntu 14.04 (Trusty Tahr)</td></tr>
<tr><td>Mother board:</td><td>Any ASUS A88X with FM2+ socket</td></tr>
<tr><td>APU :</td><td>Any AMD 7000 series APU</td></tr>
<tr><td>System BIOS:</td><td>Latest version available*</td></tr>
</table>

*Note that some System BIOS versions may not support HSA topology information, and will not support HSA device detection.

## Tested Platform

The following platform was tested extensively with AMD's HSA software stack.

<table>
<tr><td>Operating System:</td><td>Ubuntu 14.04 (Trusty Tahr)</td></tr>
<tr><td>Mother board:</td><td>ASUS A88X-PRO with FM2+ socket</td></tr>
<tr><td>APU :</td><td> AMD A10-7850 APU with Radeon(TM) R7 Graphics</td></tr>
<tr><td>System BIOS:</td><td> 0904 or greater</td></tr>
</table>

## Checking Important Platform Characteristics


## Installation Overview

Checking System BIOS version sudo dmidecode -s bios-version - should be 0904 or greater

## Installation FAQ
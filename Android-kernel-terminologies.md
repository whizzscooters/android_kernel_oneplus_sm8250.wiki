## defconfig
A file found in arch/<insert architecture name>/config with the filename <kernel name>_defconfig, it is a text file describing what the configurations of the device are, including device drivers. It is similar to that used in the compilation of Linux kernel itself, so documentations of many of the configuations are well documented.

The Oneplus 8 stock kernel is using arch/aarch64/config/kona-perf_defconfig.

## DTB/DTS/DTBO etc
These files can be found in arch/<insert architecture name>/boot. The .dts and .dtsi files are device tree files that describe how the hardware looks like. Don't modify unless a major custom kernel uses it, and even so try not to change much unless you understand what the change does. Most of the time these files can be left alone.

A device tree compiler (DTC) will compile .dts file to .dtb (Device tree binary). We need the kona-v2.1.dtb file, you need to enable the CONFIG_BUILD_ARM64_DT_OVERLAY configuration in order for this file to be generated. Take note that the DTC generated when compiling the sources will not work, grab a precompiled version or compile one yourself from the AOSP sources.

kona-v2.1.dtb needs to be added into the boot.img, in addition to the kernel image.

## Kernel modules
Kernel modules are .ko files that are loaded by the kernel. Android uses it as device drivers and needs them enabled by all kernels. However, loading kernel modules needs the signature to match and a few other modifications. Hence, these needs to be done to make sure modules work:

-Patch module.c to remove check for signatures.
-Disable Android Verified Boot. This needs to modify the dsti file, and is probably the only time you need to do so. fs/proc/cmdline.c may need to be patched to fake Android Verified Boot for Android to still be happy.
-Make sure CONFIG_MODULE_SIG and CONFIG_MODULE_SIG_FORCE are turned off. May need to turn off a few other similar kernel configurations too.
-Leave CONFIG_MODULE as turned on.
-Ensure in the defconfig files, no options are set as =m (turned on as modules), instead set them as =y (turned on and compiled into kernel image). I think Android can tell if these modules are wrong. Anyway adding more optimised kernel modules using newer compilers are a better idea.
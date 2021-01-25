Welcome to the android_kernel_oneplus_sm8250 wiki!

TODO: Write a proper wiki.

Here are the tools needed to build the kernel:
-A Linux environment. This is needed, because the tools are mostly on Linux and the source code needs a filename case sensitive filesystem (which ext4 is, NTFS is not).
- A clang cross-compiler. This is the main compiler used to compile the sources. Grab one here: https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/+archive/refs/tags/ndk-r22/clang-r383902b.tar.gz
- The binutils from gcc toolchain. They can be found here: https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/. Grab the master of "arm-linux-androideabi-4.9" and "aarch64-linux-android-4.9" branches.
- DTC. This puts together device tree files. They describe the hardware (for better explanation check Android documentations). This can be compiled from the AOSP master, but a precompiled one is here https://forum.xda-developers.com/t/tools-necessary-tools-for-building-the-pixel-2-xl-kernel.3693955/
- [Android Image Kitchen](https://forum.xda-developers.com/t/tool-android-image-kitchen-unpack-repack-kernel-ramdisk-win-android-linux-mac.2073775/). Extract the boot.img from the phone and then unpack it with the tool. Copy over the Image file and kona-v2.1.dtb and replace the zimage file and the dtb file in the original boot.img, repack it (Suggested to not just double click the repack script, but run it with the following options in a command prompt: --original --level <insert a level here. Just compress it, not sure if too large files can cause issues>).

For reference, here is my build instructions:
```
PATH="~/building/linux-x86-refs_tags_android-10.0.0_r47-clang-r353983c/bin:~/aarch64-linux-android-4.9-refs_heads_master/bin:~/building/wahoo-kernel-tools/bin:$PATH"
CROSS_COMPILE=~/aarch64-linux-android-4.9-refs_heads_master/bin/aarch64-linux-android-
export ARCH=arm64 && export SUBARCH=arm64
export CLANG_TRIPLE=aarch64-linux-gnu-
export DTC_EXT=~/building/wahoo-kernel-tools/bin/dtc
export LD_LIBRARY_PATH=~/building/linux-x86-refs_tags_android-10.0.0_r47-clang-r353983c/lib64:$LD_LIBRARY_PATH
make O=out ARCH=arm64 CC=~/building/linux-x86-refs_tags_android-10.0.0_r47-clang-r353983c/bin/clang vendor/kona-whizz_defconfig
make -j$(nproc --all) O=out \
                      ARCH=arm64 \
                      CC=~/building/linux-x86-refs_tags_android-10.0.0_r47-clang-r353983c/bin/clang \
                      CLANG_TRIPLE=aarch64-linux-gnu- \
                      CROSS_COMPILE=~/aarch64-linux-android-4.9-refs_heads_master/bin/aarch64-linux-android- \
                      CROSS_COMPILE_ARM32=~/arm-linux-androideabi-4.9-refs_heads_master/bin/arm-linux-androideabi- \
					  DTC_EXT=~/building/wahoo-kernel-tools/bin/dtc
```
This builds all required file into the out folder in the source folder.
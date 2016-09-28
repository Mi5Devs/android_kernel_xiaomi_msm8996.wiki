Welcome to the android_kernel_xiaomi_msm8996 wiki!

This is the linux kernel for Xiaomi Mi5 / Pro. 

Once you have installed the needed packages you can build it like this:

```
#clone the kernel
git clone https://github.com/Mi5Devs/android_kernel_xiaomi_msm8996 -b staging/cm-13.0-split_and_clean
cd android_kernel_xiaomi_msm8996

#download the prebuilt toolchain
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/

#use the prebuilt toolchain
export PATH=$(pwd)/aarch64-linux-android-4.9/bin/:$PATH
export CROSS_COMPILE=aarch64-linux-android-

export ARCH=arm64

#create the configs
make cyanogenmod_gemini_defconfig

#compile the kernel
make -j8
```

Outputs will be in `./arch/arm64/boot`.
Unfortunately the kernel does not boot with MIUI 8.x bootloader, so you will need a device with MIUI 7.x. 
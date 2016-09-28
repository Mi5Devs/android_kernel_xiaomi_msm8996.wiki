You will need a Linux machine with any major distribution (Debian or any of the forks, Fedora, ArchLinux). 

For ArchLinux you will need the following packages:
```
sudo pacman -S base-devel git python2 bc --needed
```

Once you have installed the needed packages you can build it like this:

```
#clone the kernel, use branch "staging/cm-13.0-split_and_clean"
git clone https://github.com/Mi5Devs/android_kernel_xiaomi_msm8996 -b staging/cm-13.0-split_and_clean
cd android_kernel_xiaomi_msm8996

#download the prebuilt toolchain
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/

#use the prebuilt toolchain
export PATH=$PWD/aarch64-linux-android-4.9/bin/:$PATH
export CROSS_COMPILE=aarch64-linux-android-

export ARCH=arm64

#create the configs
make cyanogenmod_gemini_defconfig

#compile the kernel
make -j8
```

Outputs will be in `./arch/arm64/boot`.
To be able to boot you need to append the correct "dtb" files to the kernel. Get the dtbs from the stock kernel:

```
cd arch/arm64/boot

#download stock kernel
wget https://raw.githubusercontent.com/Mi5Devs/android_device_xiaomi_gemini/cm-13.0/prebuilt/zImage

#extract the dtbs from stock kernel
wget https://raw.githubusercontent.com/dianlujitao/split-appended-dtb/master/split-appended-dtb.c
gcc split-appended-dtb.c -o split-appended-dtb
./split-appended-dtb zImage

#cat them together
cat Image.gz dtb* > Image.gz-dtb
```

Now you have a working kernel in `arch/arm64/boot/Image.gz-dtb` and can boot it like this:

```
#boot into fastboot mode
adb reboot-bootloader

#boot the kernel
sudo fastboot boot Image.gz-dtb
```
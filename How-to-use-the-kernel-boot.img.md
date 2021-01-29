You need the Android's tool, ADB and fastboot. These usually comes preinstalled when you use Android studio, but XDA developers have a zip file containing the binaries if you don't have it: [https://www.xda-developers.com/install-adb-windows-macos-linux/](https://www.xda-developers.com/install-adb-windows-macos-linux/). For those of you that already have them, find the folder which contains those files. It should be the SDK folder, under a folder called `platform-tools`. Default folder for it is: `C:\Users\<username>\AppData\Local\Android\Sdk\platform-tools`

Ensure that the phone has ADB debugging turned on. Connect it to your computer. Open the folder where ADB and fastboot is, hold the `Shift` button and right click. Click on: `Open PowerShell window here` or `Open command prompt here`.

Run the following commands to boot into the boot.img:
```
.\adb.exe reboot-bootloader
.\fastboot.exe boot <file name of boot.img>
```

To flash the boot.img, use these commands instead:
```
.\adb.exe reboot-bootloader
.\fastboot.exe flash boot <file name of boot.img>
```

Take note: Flashing is irreversible. Only flash if you know you want to flash the device. Normally booting into boot.img is good enough and allows us to switch back to stock kernel should something go very very wrong.
During the making of the README.md file, I forgot to mention the steps you need to take to before installing macOS on your system, so here's the guide:

## Results after following the guides
+ An updated BIOS revision
+ Proper kernel patches for your CPU
+ Proper BIOS settings
+ A backup of your Windows drive

## Before digging in
+ **BACKUP, BACKUP, BACKUP** your existing Windows drive first! I am not in charge for making you lost your personal files, programs, activation keys, cracks or whatever is on your drive!
> Some software I recommend are Acronis True Image, Clonezilla, and Macrium Reflect.

> Other sketchy "cloning" software such as AOMEI Partition Assistant, EaseUS Partition Master, etc. are **NOT** trustworthy, and often ask you to pay up when restoring your drive, even if you backup it up for free.

> If you're using Linux, use the GParted software, or dd? I don't know.

+ Prep a blank USB or an external hard drive for OpenCore EFI
> I recommend an external hard drive (HDD) over USB as they often worn out pretty fast, and it is SLOW.

> If you still want to use an USB, good luck, as sometimes it will stuck on "About a minute remaining" when downloading macOS.

## Steps
1. Make sure that you get yourself the latest BIOS update for your motherboard.
> Companies always trying to convince you to stay on the current BIOS revision as possible, but their often don't have support for MATS, which prevents from macOS from booting.

> Make sure to contact the power company that they guaranteed that your electricity will be stable for the time on updating the BIOS. 

2. Check if your BIOS settings are correct
+ Secure Boot **OFF**
+ TPM (fTPM) **OFF/ON**
+ Above 4G Decoding **ON, ON, ON**
+ CSM/Legacy Boot **OFF**
+ Fastboot **OFF**

3. Tweaks some settings in the OCEFI
1. ACPI:
+ Replace the SSDT-USBX.aml with the prebuilt from [here](https://github.com/dortania/Getting-Started-With-ACPI/blob/master/extra-files/compiled/SSDT-EC-USBX-DESKTOP.aml)
2. Kexts:
+ Remove USBMap.kext or USB mapped related kext and leave it there, or replace with the one you already mapped from Windows.
3. config.plist
+ Remove security features like SecureBootModel, ApECID, Vault for a successful boot.
+ Change the logging properties like AppleDebug, Target, boot-args so that when you're troubleshooting, you have a log file in the root directory of your EFI folder.



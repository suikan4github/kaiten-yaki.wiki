# Full disk encryption
## How to
[Installing Ubuntu 20.04 to the LVM on LUKS (in Japanese)](https://myn.hatenablog.jp/entry/install-ubuntu-focal-with-lvm-on-luks)
> A step-by-step guide with a detailed explanation. 

[https://help.ubuntu.com/community/Full_Disk_Encryption_Howto_2019](https://help.ubuntu.com/community/Full_Disk_Encryption_Howto_2019)
> Comprehensive guide of the Ubuntu Full Disk Encryption Installation.

[Full Disk Encryption](https://docs.voidlinux.org/installation/guides/fde.html)
> A step-by-step guide of the Void Linux installation, in the Void Handbook. This guide doesn't use the void-installer. 

[Install LVM LUKS](https://wiki.voidlinux.org/Install_LVM_LUKS)
> Another step-by-step guide for Void Linux, in the Void Wiki. While this page is deprecated, this procedure with the void-installer is helpful to develop the Kaiten-yaki.

## Technical Explanation
[dm-crypt/System configuration](https://wiki.archlinux.org/title/Dm-crypt/System_configuration)
> A comprehensive guide to set up the system for the encrypted installation, in the archlinux.org. The information around cpio hook is very important to understand how the kernel decrypts the given root volume. 

# Dual-booting
## How to
[Dual Booting Ubuntu With Windows 10 Pro With BitLocker Encryption](https://itsfoss.com/dual-boot-ubuntu-windows-bitlocker/)
> A Beginner's guide to installing Ubuntu to 
> - UEFI system
> - Bitlocker enabled Windows. 
>
> The biggest point is to disable the BitLocker at first and then re-enable it at last. Otherwise, changing the UEFI partition lets the BitLocker ask passphrase every time. 

## Technical Explanation
[Dual Boot with Windows](https://wiki.archlinux.org/title/Dual_boot_with_Windows#Linux_before_Windows)
> A Comprehensive guide of dual boot in archlinux.org. 

# Other 

[Ubunt Desktop Installer](https://github.com/canonical/ubuntu-desktop-installer)
> Ubuntu is making a new desktop installer. They are talking about the full disk encryption. 

The full disc encrypted dual booting of Windows and Linux is pretty easy in UEFI system. But there are several things you have to take care of. 

In this application note, we assume there is a Windows already installed and using BitLocker. 
## Prerequisite
The followings are very important: 
- Turn off the fast boot in Windows. 
- Suspend the BitLocker protection. 

The Fast boot prevents the Windows shutdown completely. It keeps the internal condition of the Windows in the file system and skips some initialization to speed up. This may be affected accidentally, during the co-installed Linux works. Thus, it has to be turned off. 

The BitLocker is not only encrypting the system but also watching the boot mechanism was interfaced by some third party. Thus, if you install Linux along with Windows, the BitLocker detects the change of the boot mechanism ( by GRUB ) and asks you to type the recovery key. To prevent this harmful situation, you should suspend the BitLocker during the installation of Linux. 

Regarding the detail of the BitLocker, see the [BitLocker recovery guide](https://docs.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-recovery-guide-plan) by Microsoft. 

## Installation ( UEFI )
Following is the procedure. 

1. Turn off the Fast boot of Windows. 
1. Suspend the BitLocker of Windows.
1. [Make a LUKS volume on the new partition and Install Linux as Full Disk Encryption with Kaiten-Yaki](AN04:-How-to-make-LUKS-volume-on-the-favorite-partition).
3. Resume BitLocker encryption to Windows. 

Regarding the Full Disk Install by Kaiten-yaki, you need to care about the custom partition encryption. See [[AN04: How to make LUKS volume to the favorite partition|AN04:-How-to-make-LUKS-volume-to-the-favorite-partition]].



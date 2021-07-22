In case the GRUB is broken in a system, the system is unable to boot. Unfortunately, the LiveCD doesn't have the grub. So, it is not helpful. 

The [Super Grub2 Disk](https://www.supergrubdisk.org/super-grub2-disk/)  is a very strong ISO image that can salvage your system easily, even if it is fully encrypted. You can recover your system easily by using this menu-driven software. 

## Note on the dual booting with Windows
The following sequence will overwrite the Windows boot loader. Make sure you did back up the BitLocker recovery key. And then suspend the BitLocker before the following tasks, to prevent the Windows prompts to input the BitLocker recovery key.  

## Prerequisite 
First of all, download an image of the Super Grub2 Disk from the [official site](https://www.supergrubdisk.org/super-grub2-disk/). And then, create a bootable media of the Super Grub2 Disk. 

## If the EFI data is still alive
Let's start with the easiest way. If you are lucky, there are still GRUB programs that exist in the EFI partition, and you can boot your system from that data.

Start your system with the Super Grub2 Disk. You will see a GRUB menu like below. To try the easy recovery, select the "Detect and show boot methods" and type the ENTER key.

![](image/an05_01_detect.png)

Then, GRUB will show you the possible resources you can you. Choose the most preferable menu and type the ENTER key. For your information, the GRUB program is stored in the /efi/ubuntu directory. In the example below, (hd1,gpt1)/efi/ubuntu/grubx64.ef seems to be the correct one. 

![](image/an05_02_salvage_efi.png)

If the choice is correct and still program/data are alive, GRUB runs boot sequence and asks you to type the passphrase. After typing correctly, you will see your system start as normal. 

![](image/an05_03_salvaged_efi.png)

Once your system is booted, make sure to re-install the GRUB to fix the problem. 
```sh
sudo grub-install
```

## If the EFI data is not alive
If you are unlucky or using BIOS system, Super Grub2 Disk might not find the easy way to boot. In this case, you need to boot from the encrypted root. 

To enable the volume decrypting, select the "Extra GRUB2 functionality..." and type the ENTER key. 
![](image/an05_04_extra_func.png)

And then, select the "Mount encrypted volumes (LUKS and geli)" and type ENTER key.

![](image/an05_05_mount_encrypted.png)

Now, GRUB searches for the encrypted partition and asks to type the passphrase to open. After typing the correct passphrase, GURB returns to the menu automatically by 5 seconds. 

![](image/an05_06_passphrase.png)

Then, enable the LVM. 

![](image/an05_07_enable_lvm.png)

Now, the encrypted partition is decrypted, and LVM logical volumes are mounted. We can try the "Detect and show boot methods" again. 

![](image/an05_08_detect.png)

By scrolling, you will see the list of your GRUB menu. Choose the appropriate one and type ENTER key. You will see your system starts. 

![](image/an05_09_booting_linux.png)


Once your system is booted, make sure to re-install the GRUB to fix the problem. 
```sh
sudo grub-install
```

## Conclusion

The Super Grub2 disc is a strong and easy tool to salvage your Linux system when the GRUB is broken. 

On the other hand, restoring your Linux GRUB may change the Windows boot loader and let it ask you the BitLocker recovery key. To be sure to backup your data and recovery key. Also, suspend the BitLocker protection before fixing your GRUB. After you fix the GRUB, you can resume the BitLocker again. 
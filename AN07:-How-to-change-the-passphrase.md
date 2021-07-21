Sometimes, user want to change the passphrase of the LUKS volume. The major reasons are : 
- Update security.
- [Shorten the waiting time|AN03:-The-ITERTIME-parameter-and-vulnerability]].

In anyway, changing LUKS passphrase is tricky. This application note explain how to change the LUKS passphrase. 

## Prerequisite
- The system was installed by Kaiten-Yaki.
- Working in the booted system. Not in the LiveCD system.
- At least one vacant LUKS key slot. 

The usage of the slot can be checked by the following command : 
```sh
sudo cryptsetup luksDump /dev/sda1 | grep -i ABLED
```
For example : 
```sh
takemasa@mate-vm:~$ sudo cryptsetup luksDump /dev/sda1 | grep -i ABLED
Key Slot 0: ENABLED
Key Slot 1: ENABLED
Key Slot 2: ENABLED
Key Slot 3: DISABLED
Key Slot 4: DISABLED
Key Slot 5: DISABLED
Key Slot 6: DISABLED
Key Slot 7: DISABLED
```
In this example, Slot 3-7 are vacant. 

## Changing user passphrase
The user passphrase is the one that user types during the boot. To change the user passphrase, follow the procedure : 
1. Add temporary passphrase.
1. Investigate the key slot of the existing user passphrase.
1. Kill the key slot of the existing user passphrase.
1. Add a user passphrase.
1. Delete the temporary passphrase.

The temporary passphrase is redundant. You can change the passphrase without it. For example, you can use cryptsetup luksConvert to change the key directory. But a media failure during the conversion makes your system un-bootable. The procedure with the temporary passphrase reduces this risk.

### Add temporary passphrase
Use cryptsetup to add a temporary passphrase. Any easy passphrase is OK. For example "foo". 
```sh
sudo cryptsetup luksAddKey --iter-time=<duration> /dev/sdXN
```
Where X is device identifying string like A, B, C... N is number like 1, 2, 3. The device name is depend on the system. Check your device name at first. Duration is the time of the hash calculation between entering passphrase to the end of hash value calumniation. The unit is millisecond. See [AN03|AN03:-The-ITERTIME-parameter-and-vulnerability]] for details.

Next, confirm the temporary passphrase is correctly set or not. Following command ask you to type the passphrase, and then, display which slot is matched. 
```sh
sudo cryptsetup luksOpen -v --test-passphrase /dev/sdXN
```
Following is an example of the adding temporary passphrase and confirmation. The temporary passphrase is set to the key slot 3. 
```sh
takemasa@mate-vm:~$ sudo cryptsetup luksAddKey --iter-time=50 /dev/sda1
Enter any existing passphrase: 
Enter new passphrase for key slot: 
Verify passphrase: 
takemasa@mate-vm:~$ sudo cryptsetup luksDump /dev/sda1 | grep -i ABLED
Key Slot 0: ENABLED
Key Slot 1: ENABLED
Key Slot 2: ENABLED
Key Slot 3: ENABLED
Key Slot 4: DISABLED
Key Slot 5: DISABLED
Key Slot 6: DISABLED
Key Slot 7: DISABLED
takemasa@mate-vm:~$ sudo cryptsetup luksOpen -v --test-passphrase /dev/sda1
Enter passphrase for /dev/sda1: 
Key slot 3 unlocked.
Command successful.
takemasa@mate-vm:~$ 
```
### Investigate the key slot of the existing user passphrase
After adding temporary passphrase, investigate 

```sh
sudo cryptsetup luksOpen -v --test-passphrase /dev/sdXN
```


```sh
takemasa@mate-vm:~$ sudo cryptsetup luksOpen -v --test-passphrase /dev/sda1
Enter passphrase for /dev/sda1: 
Key slot 0 unlocked.
Command successful.
```


### Kill the key slot of the existing user passphrase
```sh
takemasa@mate-vm:~$ sudo cryptsetup luksKillSlot /dev/sda1 0
Enter any remaining passphrase: 
takemasa@mate-vm:~$ sudo cryptsetup luksDump /dev/sda1 | grep -i ABLED
Key Slot 0: DISABLED
Key Slot 1: ENABLED
Key Slot 2: ENABLED
Key Slot 3: ENABLED
Key Slot 4: DISABLED
Key Slot 5: DISABLED
Key Slot 6: DISABLED
Key Slot 7: DISABLED
```
### Add a user passphrase
```sh
takemasa@mate-vm:~$ sudo cryptsetup luksAddKey --iter-time=50 /dev/sda1
Enter any existing passphrase: 
Enter new passphrase for key slot: 
Verify passphrase: 
takemasa@mate-vm:~$ sudo cryptsetup luksOpen -v --test-passphrase /dev/sda1
Enter passphrase for /dev/sda1: 
Key slot 0 unlocked.
Command successful.
```
Delete the temporary passphrase
```sh
takemasa@mate-vm:~$ sudo cryptsetup luksOpen -v --test-passphrase /dev/sda1
Enter passphrase for /dev/sda1: 
Key slot 3 unlocked.
Command successful.
takemasa@mate-vm:~$ sudo cryptsetup luksKillSlot /dev/sda1 3
Enter any remaining passphrase: 
takemasa@mate-vm:~$ 
```

```sh
takemasa@mate-vm:~$ sudo cryptsetup luksOpen -v --test-passphrase /dev/sda1 -d /etc/luks/boot_os.keyfile
Key slot 2 unlocked.
Command successful.
takemasa@mate-vm:~$ sudo cryptsetup luksDump /dev/sda1 | grep -i ABLED
Key Slot 0: ENABLED
Key Slot 1: ENABLED
Key Slot 2: ENABLED
Key Slot 3: DISABLED
Key Slot 4: DISABLED
Key Slot 5: DISABLED
Key Slot 6: DISABLED
Key Slot 7: DISABLED
takemasa@mate-vm:~$ sudo cryptsetup luksAddKey --iter-time=50 /dev/sda1 /etc/luks/boot_os.keyfile
Enter any existing passphrase: 
takemasa@mate-vm:~$ sudo cryptsetup luksDump /dev/sda1 | grep -i ABLED
Key Slot 0: ENABLED
Key Slot 1: ENABLED
Key Slot 2: ENABLED
Key Slot 3: ENABLED
Key Slot 4: DISABLED
Key Slot 5: DISABLED
Key Slot 6: DISABLED
Key Slot 7: DISABLED
takemasa@mate-vm:~$ sudo cryptsetup luksKillSlot /dev/sda1 2
Enter any remaining passphrase: 
takemasa@mate-vm:~$ sudo cryptsetup luksDump /dev/sda1 | grep -i ABLED
Key Slot 0: ENABLED
Key Slot 1: ENABLED
Key Slot 2: DISABLED
Key Slot 3: ENABLED
Key Slot 4: DISABLED
Key Slot 5: DISABLED
Key Slot 6: DISABLED
Key Slot 7: DISABLED

```

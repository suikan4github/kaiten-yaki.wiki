```sh
sudo cryptsetup luksDump /dev/sda1 | grep -i ABLED
```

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

```sh
sudo cryptsetup luksAddKey /dev/sda1
```

```sh
sudo cryptsetup luksAddKey --iter-time=50 /dev/sda1
```

```sh
sudo cryptsetup luksOpen -v --test-passphrase /dev/sda1
```

```sh
takemasa@mate-vm:~$ sudo cryptsetup luksAddKey /dev/sda1
Enter any existing passphrase: 
Enter new passphrase for key slot: Error reading passphrase from terminal.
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


```sh
takemasa@mate-vm:~$ sudo cryptsetup luksOpen -v --test-passphrase /dev/sda1
Enter passphrase for /dev/sda1: 
Key slot 0 unlocked.
Command successful.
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

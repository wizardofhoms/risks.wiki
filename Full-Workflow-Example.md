
This page shows a complete worflow using the `risks` CLI, akin to a "Getting started" tutorial.
In order to follow this page, you need:

- The vault AppVM configured according to the [installation instructions](./Installation)
- A SDCard (or a USB device) to be used as a hush device.
- (Optional) another USB device to be used as backup medium.

Note that all commands below do not make use of the `--verbose/-v` command flag, since for
some commands, it would produce too much output. This flag can be used the first time you
use a command, if you are interested in all the steps that are taken (the code makes an 
extensive use of verbose logging), but for most practical purposes you won't need it.

## Preparing devices

### Hush
First we need to setup the SDCard to be used as a hush device. The following command will:
- Wipe all data on the device
- Create partitions according to either defaults or values specified by command flags.
- Encrypt the filesystem of one partition with LUKS.
- Write a udev rule into a file that `risks` will automatically link to its equivalent in `/etc/udev/rules.d/`
- Copy the `risks` CLI and its completions into the hush device (under `.risks/`), along with a small install scriptlet.
  This is done for maximum portability of the hush device itself: if used on another computer, you can quickly
  install the `risks` tools onto the machine, and use the device as normal.

First attach the SDCard to your vault, with one of these methods:
- Use the devices GUI in the Qubes systray.
- Use the `qvm-block attach <device>` command in a dom0 terminal.
- If the [risk](https://github.com/wizardofhoms/risk) dom0 CLI is installed, use `risk hush attach`.

The following shows the formatting process of a new device:
```
user@vault-demo $ risks hush format /dev/xvdi
risks  .  Overwriting and partitioning SDCARD
1997537280 bytes (2.0 GB, 1.9 GiB) copied, 187 s, 10.7 MB/s
dd: error writing '/dev/xvdi': No space left on device
1909+0 records in
1908+0 records out
2000683008 bytes (2.0 GB, 1.9 GiB) copied, 281.76 s, 7.1 MB/s
risks  .  Creating partitions
risks  .  Creating LUKS filesystem
Enter passphrase for /dev/xvdi2: 
Verify passphrase: 
Key slot 0 created.
Command successful.
Enter passphrase for /dev/xvdi2: 
risks  .  Making filesytem and setting up high-level encryption (fscrypt)
risks  .  Setting Udev rules for hush partition 
risks  .  Copying risks scripts onto the hush partition
risks  .  Setting Udev rules for hush partition 
risks  .  No link to hush udev rules detected, setting it persistent and for this session
risks (*) Successfully formatted and prepared SDcard as hush device
```
Following this, you **must** detach the SDCard from the vault qube, and attach it again,
so that the newly created udev rules takes effect on the mapping mechanism.

### Backup (optional, recommended)
Next we can do the same process for another device used as a backup medium. 
The command structure is the same, and the steps taken are also similar:
- Wipe all data on the device
- Encrypt the filesystem the partition with LUKS.

```

```

## Creating an identity

Now that our devices are ready to store identity secrets and/or their data, we can create a new identity.
Note that the process takes a few moments (not hours), and that you should not "panic" if things look a bit slow.

The command to create identity requires 3 parameters:
- A "full name" to be used as the full name for the GPG key UID. This needs to be quoted if containing spaces.
  You can also use a single nym instead. This name is also used to to compute/resolve various paths for the identity,
  so if you choose a full name such as "John Doe", `risks` will use this name as is in the GPG key, but will modify
  it to be "John_Doe" when using it in the code and for file resolution. As well, when opening the identity, you will
  need to use `risks open identity John_Doe`.

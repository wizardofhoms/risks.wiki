
This page describes with a general overview how components and tools interact together to implement the RISKS workflow.

## SDCard

I choose a [Secure Digital Card](https://en.wikipedia.org/wiki/Secure_Digital) for storing key-files because:

* it's a cheap and common device
* sdcard readers are available out of the box in a good number of laptops
* USB sdcard readers are common and cheap
* it's small factor, light and comfortable
* in _microsd_ format, it can be easily swallowed (in case of need!)
* forgotten inside the slot, it doesn't break when the pc is pushed inside the hand bag
* it's a raw container with few electronic parts: robust and hard to tamper with
* it can be replaced with a common usb pen-drive or usb hard-drive
* easy to clone
* a clone can be easily hidden in some secure place
* it can be hidden among other photo-camera sdcard and can pass checkpoints undetected
* it can be easily sent via regular mail
* it can be used read-only mode but it can be written any time

## Vault and secrets

_vault_ handles secrets, passwords and GPG credentials. It hosts an its filesystem a directory 
named _graveyard_ `(~/.graveyard)` which contains _secret-files_ where data is encrypted and stored.

## Sdcard and keys

I use a partitioned sdcard to store the _key-files_ required to open the _secret-files_ laying in the _graveyard_.
The partition containing the key-files, called _hush-partition_, is encrypted with LUKS and protected by a passphrase (no binary-key).
In short, the sdcard does not contain data, it only stores the private keys needed to unlock _secret-files_ (tombs, and LUKS coffin)

## Coffins and Tombs

I classify the _secret-files_ contained in the _graveyard_ as _coffin-files_ and _tomb-files_.

Both are LUKS filesystem with the same security level, so there is essentially _no difference_
in their functioning, and in the tools they use to encrypt/lock/unlock/store data. 

The differences between an identity's _coffin-file_ and its _tomb-files_ are the following:
* the management: _tomb-files_ are managed by [Tomb](https://www.dyne.org/software/tomb), a very comfortable wrapper for `cryptsetup`, while _coffin-file_ are managed by `cryptsetup`
* the passphrase: _tomb-files_ require a key-file plus a mnemonic passphrase to be opened. _Coffin-files_ need just a key-file on the hush device.

There are good reasons why we don't store all data, including the GPG files, in tombs.
This is going to be briefly explained below, however it is possible that it will still
be unclear to some readers. To get a good grasp, check the [Simplified-Workflow](./Simplified-Workflow) page.

### Coffin file
In the _coffin-file_ I store just the GPG-files of the identity (Joe). 
Each identity has only one _coffin-file_, in which all GPG files (except GPG private keys) are stored.

The _coffin-file_ uses a binary key-file without passphrase (passphrase-less) stored inside the 
_hush-partition_. Opening a coffin-file requires no mnemonic effort and it's done with a passphrase-less 
script (`risq`). When a _coffin-file_ is open, _vault_ is able to provide GPG functionality to any other qube.

> Note1: Using passphrase-less _coffin-files_ means that who can open the _hush-partition_ can also 
> access my _coffins_. This is indeed a weak point not so weak as it seems because GPG is also 
> protected by its passphrase. This is why GPG passphrases must be strong and well done.

### Tomb files
In _tomb-files_ I usually store generic secret files and directories of files. Each one is protected by a 
different GPG encrypted binary key stored in the _hush-partition_.

Opening a _tomb-file_ requires both the binary key and the GPG decryption, which requires to provide a passphrase.

This means that no _tomb-file_ can be opened until:
- The right _coffin-file_ is opened, e.g that the identity GPG keyring is configured is mounted. 
- As a prerequisite, that the hush device is available to deliver the _coffin-file_ decryption key.
- GPG is fully configured.

Basically the _vault_ qube is configured with the GPG-split technique (and other split-techniques) 
which lets other qubes to access the _vault_ GPG agent after the Qubes OS authorization step is 
cleared (it asks for the GPG-passphrase).

I can manage both the _coffin-file_ and the _tomb-file_ inside the _vault_ qube using `risks`, 
while inside any other authorized _qube_ I can manage just _tomb-files_ with `risq`.

## Credentials and passphrases

I manage the _pass-files_ for each identity with `pass`. In most of the cases I use `mpw` seamlessly within `pass`.

This grants R.I.S.K.S. credentials management to match these features:

* each identity has its own _tomb-file_ for credentials
* I need just one master password for all the identities but each pass-tomb-file is protected by a different GPG
* password-files follow a lean scheme with very few rules. This allows to store any kind of text and offers maximum freedom


# Installation

## Notes

- There are only two files to be installed in the vault VM: the `risks` CLI, and its `_risks` completion script.
  Since these scripts are used to handle sensitive data, you should spend the **required** time to thorougly review
  the code in them. A good hour should be needed for this, since these scripts are quite long (although most
  of the CLI is auto-generated, and redundant, so quickly reviewed).
- It is strongly advised to use a `debian-minimal` template for the vault: all installation instructions are
  adapted for this distribution.

## Installing required packages 

### TemplateVM packages
First, install most packages through `apt` in the TemplateVM:
```
sudo apt install zsh cryptsetup steghide dosfstools wipe xclip pass e2fsprogs qubes-gpg-split gnupg2 socat pinentry-curses ssh-akspass-gnome libnotify-bin sox haveged rng-tools
```

We then install `fscrypt`, a high-level encryption tool, and used by `risks` identities to encrypt their own directories 
(graveyards). For this tool to be built, we unfortunately need to have a Go toolchain, which needs internet access. 
The following steps should thus probably be done in another AppVM with internet access, preferably a Fedora one since 
Debian Go toolchains are outdated.
```
sudo dnf install golang-go make pam-devel
go get -d github.com/google/fscrypt/...
cd $GOPATH/src/github.com/google/fscrypt
make
qvm-copy ./bin/fscrypt # Copy to TemplateVM
```
Then, install the produced binary into the `vault` **TemplateVM** (because we need to set the root fscrypt config):
```
sudo cp /home/user/QubesIncoming/<disp_where_fscrypt_was_build>/fscrypt /usr/bin
```

Finally, we install the tomb tool. First download the tomb script from a VM with internet access and copy it in our TemplateVM:
```
cd /tmp
wget -c https://files.dyne.org/tomb/Tomb-2.9.tar.gz
wget -c https://files.dyne.org/tomb/Tomb-2.9.tar.gz.sha
sha256sum -c Tomb-2.9.tar.gz.sha
qvm-copy Tomb-2.9.tar.gz
```

After, install the tomb script in the TemplateVM:
```
cd ~/QubesIncoming/<vm_where_tomb_was_downloaded>
tar xvfz Tomb-2.9.tar.gz
cd Tomb-2.9
sudo make install
cd ..
rm -fR Tomb-2.9
```

### AppVM vault packages
After this, we will install the `spectre` password tool. All the steps below (except cloning the spectre-cli repository),
are performed directly in the `vault` AppVM: thus, all build dependencies will disappear at the next reboot, and the
`spectre` binary will remain in `/usr/local/bin`. While you can simply follow the instructions below, you can also find 
them on [the spectre-cli repo](https://gitlab.com/spectre.app/cli).

Install dependencies in the AppVM: 
```
sudo apt install libncurses6 libsodium23 libjson-c5
```
In another VM with internet access, clone the spectre-cli repository, and copy it in the vault AppVM:
```
git https https://gitlab.com/spectre.app/cli
qvm-copy cli
```
In the vault AppVM, go in the directory, build the binary, run the tests, and install the binary (in `/usr/local/bin`):
```
cd /home/user/QubesIncoming/<disp_where_cli_wasdownloaded>/cli 
./build
./spectre-cli-tests
./install
```

## Remaining setup

### In the TemplateVM
Enable filesystem encryption in the TemplateVM, needed by fscypt. Note that although the target directories will
will not persist in the vault VM, the template holds the settings that we create with the following command:
```
sudo /sbin/tune2fs -O encrypt /dev/xvdb     # xvdb the device storing the /rw filesystem
```
In the TemplateVM, initialize the fscrypt tool (which will create a conf in `/etc/fscrypt.conf` 
and a `/.fscrypt` directory). Answer "yes" to the fscrypt prompt, then shutdown the template:
```
sudo fscrypt setup
sudo poweroff
```

### In the vault AppVM
First, we disable history in the VM. ZSH, by default does not save any history. Ensure you don't have these settings in `.zshrc`.
For `bash`, use the following commands:
```
echo 'unset HISTFILE' >> .bashrc
source .bashrc
wipe -f .bash_history
```
Then, we disable swap for the VM, since `tomb` requires it to be off.
```
sudo sh -c "sed 's/bin\/sh/bin\/bash/g' -i /rw/config/rc.local"
sudo sh -c 'echo "swapoff -a" >> /rw/config/rc.local'
```
We poweroff the vault AppVM, and start it again to install the `risks` scripts.

## Installing risks

Now that our vault VM is fully set up with required tools, we can install the `risks` tools.
Download one of the releases, containing the CLI and its completions, and move them to the vault AppVM:
```
wget
```

Copy the files to their respective places (adapt the directories of this example), and launch a new terminal to load changes:
```bash
# Command script
sudo cp QubesIncoming/joe-dvq/risks /usr/local/bin/risks && sudo chmod +x /usr/local/bin/risks
# Completions
sudo mkdir -p /usr/local/share/zsh/site-functions
sudo cp QubesIncoming/joe-dvq/_risks /usr/local/share/zsh/site-functions/_risks
```

## Initial setup

A few things remain to be done for `risks` to work correctly. First, run the CLI without command.
This will create a `~/.risks/` directory and will write the default configuration file in it:
```
$ risks
risks  .  Creating RISKS directory in /home/user/.risks
risks  .  Writing default configuration file to /home/user/.risks/config.ini
```

You can check the generated configuration file `~/.risks/config.ini`, which stores all values needed by `risks`.
By default, none of those settings need to be changed. Should you want to modify them, you can either edit
the configuration file in place, or use `risks config set <variable> <value>` commands (autocompleted).


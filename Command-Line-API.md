
## Risks
`risks` - Identity creation and management tool
```
  hush      Format or manage the hush partition mount points and read/write permissions
  backup    Create, manage, restore or use backup devices and partitions
  create    Create new identities or associated data stores/tombs
  open      Open an identity or some of its associated data stores
  close     Close an identity or some of its associated data stores
  list      Show currently open data stores
  slam      Close all active identities and unmount hush/backup partitions
  gpgpass   Copy the identity GPG passphrase to the clipboard
  delete    Delete identities or associated data stores and backups
  load      Copy some resource to a VM where to use it (completed)
  save      Move some data coming from another VM to a (tomb) directory
  kv        Manage the small key=value store used by other commands/functions
  config    Manage the risk global configuration
```

## Hush
`risks hush` - Format or manage the hush partition mount points and read/write permissions
```
  mount    Mount the hush drive
  rw       Set read-write permissions on the hush partition
  ro       Set read-only permissions on the hush partition
  umount   Unmount the hush drive
  format   Format a drive for storing identity secrets (GPG/coffin/age keys)
```

## Backup
`risks backup` - Create, manage, restore or use backup devices and partitions
```
  mount      Mount the backup partition/device
  umount     Unmount the current backup drive
  format     Format and setup a drive for as a risks backup medium
  identity   Backup the graveyard and the GPG coffin file for the current identity, active or specified.
  hush       Backup only the raw hush device image
```

## Config
`risks config` - Manage the risk global configuration
```
  set     Set a configuration variable to a value
  get     Print the value of a configuration variable
  unset   Delete the value of a configuration variable
  list    List all configuration variables
```

## Create
`risks create` - Create new identities or associated data stores/tombs

```
  identity   Create a new GPG identity, with SSH/password-store/Signal and associated tombs
  tomb       Create a new tomb
```

## Delete
`risks delete` - Delete identities or associated data stores and backups

```
  identity   Delete an identity and all its associated stores.
  tomb       Delete a tomb owned by the active identity
```

## Open
`risks open` - Open an identity or some of its associated data stores

```
Usage:
  risks open RESOURCE [IDENTITY] [options]
  risks open --help | -h

Arguments:
  RESOURCE
    Datastore (tomb) or full identity (coffin/GPG/SSH,etc) to open

  IDENTITY
    Identity owning the store. Optional only if a the store to open is a tomb
    and an identity is active.

Examples:
  open identity john_doe       # Opens gpg coffin and mgmt/pass/ssh/signal tombs
  open gpg john_doe            # Opens the GPG keyring for identity 'john_doe'
  open ssh                     # Opens the ssh tomb for the active identity
  open pass [identity]         # Opens the password-store for active identity
```

## GPGPass
`risks gpgpass` - Copy the identity GPG passphrase to the clipboard

```
Usage:
  risks gpgpass [IDENTITY] [options]
  risks gpgpass --help | -h

Options:
  --timeout, -t TIMEOUT
    Clear the clipboard after this many seconds
    Default: 45

Arguments:
  IDENTITY
    Identity for which to copy the GPG passphrase. Optional if an identity is
    active.

Examples:
  gpgpass john_doe         # Copy john_doe's GPG key passphrase
  gpgpass                  # Copy the current identity's GPG key passphrase
```

## Close
`risks close` - Close an identity or some of its associated data stores

```
Usage:
  risks close RESOURCE [IDENTITY] [options]
  risks close --help | -h

Arguments:
  RESOURCE
    Datastore (tomb) or full identity (coffin/GPG/SSH,etc) to close

  IDENTITY
    Identity owning the store. Optional only if a the store to close is a tomb
    and an identity is active.

Examples:
  close identity john_doe      # Closes gpg coffin/all tombs for 'john_doe'
  close identity               # Closes gpg coffin/all tombs for active identity
  close pass                   # Closes password-store tomb for active identity
```

## Slam
`risks slam` - Close all active identities and unmount hush/backup partitions

## KV
`risks kv` - Manage the small key=value store used by other commands/functions

```
Usage:
  risks kv [command]
  risks kv [command] --help | -h

Commands:
  set     Set a variable to a value
  get     Get the value of a variable
  unset   Unset an existing variable
  list    List all key=value pairs in the store
  clean   Delete all key=value pairs in the store
```

## List
`risks list` - Show currently open data stores

```
Usage:
  risks list [RESOURCE]
  risks list --help | -h

Arguments:
  RESOURCE
    Datastore types to list (all if not provided)

Examples:
  list coffins         # Lists open GPG coffins
  list tombs           # Lists open tombs
```

## Load
`risks load` - Copy some resource to a VM where to use it (completed)

```
Usage:
  risks load RESOURCE DEST_VM [IDENTITY] [options]
  risks load --help | -h

Options:
  --close-tomb, -c
    Immediately close the tomb after sending the files

Arguments:
  RESOURCE
    Name of a tomb containing the data to be transfered. The tomb will be opened
    if needed

  DEST_VM
    Destination VM

  IDENTITY
    Identity owning the tomb (optional if an identity is active)
```

## Save
`risks save` - Move some data coming from another VM to a (tomb) directory

```
Usage:
  risks save SOURCE_VM RESOURCE [IDENTITY] [options]
  risks save --help | -h

Options:
  --close-tomb, -c
    Immediately close the tomb after saving the files

Arguments:
  SOURCE_VM
    Source VM, which has an equivalent directory in ~/QubesIncoming/

  RESOURCE
    Name of a tomb containing the data to be transfered. The tomb will be opened
    if needed

  IDENTITY
    Identity owning the tomb (optional if an identity is active)
```


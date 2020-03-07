```
SYNOPSIS:
   duplicacy set - Change the options for the default or specified storage

USAGE:
   duplicacy set [command options]

OPTIONS:
   -encrypt, e[=true]           encrypt the storage with a password
   -no-backup[=true]            backup to this storage is prohibited
   -no-restore[=true]           restore from this storage is prohibited
   -no-save-password[=true]     don't save password or access keys to keychain/keyring
   -nobackup-file <file name>   Directories containing a file with this name will not be backed up
   -key                         add a key/password whose value is supplied by the -value option
   -value                       the value of the key/password
   -storage <storage name>      use the specified storage instead of the default one
   -filters <file path>         specify the path of the filters file containing include/exclude patterns
```

The *set* command changes the options for the specified storage.

The `-e` option turns on the storage encryption.  If specified as `-e=false`, it turns off the storage encryption.

The `-no-backup` option will not allow backups from this repository to be created.

The `-no-restore` option will not allow restoring this repository to a different revision.

The `-no-save-password` option will require every password or token to be entered every time and not saved anywhere.

The `-key` and `-value` options are used to store (in plain text) access keys or tokens need by various storages.  Please refer to the [[Managing Passwords]] section for more details.

You can select a storage to change options for by specifying a storage name using the `-storage` option.

With the `-filters` option, you can specify the path of the file containing include/exclude patterns rather than the default one (`.duplicacy/filters`).

The `-nobackup-file` option was [introduced in version 2.1.1](https://forum.duplicacy.com/t/version-2-1-1-has-been-released/1031?u=christoph) after discussion [here](https://forum.duplicacy.com/t/file-exclusion-based-on-file-attributes-folder-exclusion-based-on-contained-file-name/485?u=christoph).
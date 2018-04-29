There is always a danger of losing all your data if they are stored only in one storage.  It is therefore highly recommended to back up your data to at least two storages.  Duplicacy provides a unique tool to make the redundant backup solution super easy.

When a repository is initialized you always provide the url to the default storage which will be initialized if it hasn't been.

```
cd /path/to/repository
duplicacy init repository_id onsite_storage_url
```

You can add additional storages to this repository by running the [[add]] command.  The first argument to the [[add]] command is the name of the storage that can be used to refer to this storage by other commands.  The name of the default storage is `default`.

```
duplicacy add offsite repository_id offsite_storage_url  # add an additional storage named offsite
```

Now when you run the [[backup]] command, by default the backup will be stored to the default storage:

```
duplicacy backup
```

You can run the [[backup]] command again with the backup going to a different storage:

```
duplicacy backup -storage offsite
```

This works, but is not the best practice for two reasons.  First, running the backup twice consumes more CPU and disk resources and takes longer times.  Second, if some files change between these two backup commands then you would get two different backups, making the management of backups on these two storages a bit more complex.

The recommended way is to use the [[copy]] command to copy from the default storage to the additional storage.  This way, you'll always get identical backups on both storages:

```
duplicacy copy -from default -to offsite
```

Of course you may be able to use third-party tools, such as rsync or rclone, to copy the content of one storage to another.  But compared with rsync/rclone, the [[copy]] command can copy only a selected set of revisions instead of everything.  Moreover, if two storages are set up differently (such as when one is encrypted and the other is not) then the [[copy]] command is your only choice.

It is also possible to run the [[copy]] command directly on your onsite storage server.  All you need to do is to create a dummy repository there, and then initialize it with the same default storage (but as a local disk) and add the same additional storage:

```
# log in to your local storage server
mkdir -p \path\to\dummy\repository
cd \path\to\dummy\repository
duplicacy init repository_id onsite_storage_url
duplicacy add -copy default offsite repository_id offsite_storage_url
duplicacy copy -from default -to offsite
```

This not only frees your work computer from running the copy command, but also speeds up the copy process, since now Duplicacy can read chunks from a local disk instead of over the network.

### Multiple cloud storages without a local storage

If you're backing up to two cloud storage providers without a local storage, issuing a [[copy]] command between two cloud storages will cause all data to be downloaded from one cloud storage, and uploaded to the other. This can be slow, and may incur extra download costs. To avoid this - while maintaining identical backups on both storages - you can add the destination storage twice, with two different repository ids.  One is used to issue "direct" backups to the destination cloud storage, and the other is used to copy backups from the source storage to the destination storage.  A "direct" backup will hopefully have many duplicate chunks with a "copied" backup performed later by a the `copy` operation (if there are files changes between the direct backup and the copy), thus significantly reducing the amount of traffic needed to download chunks from the source storage and to upload chunks to the destination storage.

```
duplicacy init my-backups --storage-name backblaze b2://bucket
duplicacy add -copy backblaze wasabi my-backups wasabi://bucket    # used for copy
duplicacy add wasabi-direct my-backups-direct wasabi://bucket      # used for direct backup
duplicacy backup -storage backblaze
duplicacy backup -storage wasabi-direct
duplicacy copy -from backblaze -to wasabi
```

### Pruning
It is worth mentioning that the [[copy]] command is non-destructive, so pruned data from one storage will not be automatically pruned on the copy.

Example: `duplicacy copy -from onsite -to offsite`

For a system running regular [[copy]] and [[prune]] operations, the following scenarios are possible:

- If pruning onsite only, offsite storage will never be pruned.
- If onsite pruning is equal to offsite pruning, this is perfectly fine.
- If onsite pruning is more aggressive than offsite pruning, this would work (but is not a great idea).
- If onsite pruning is less aggressive than offsite pruning, this would work (but be inefficient to keep copying data that will be imminently pruned). If you wanted to keep the offsite storage lighter than onsite you would need to use specific revision numbers during copy.
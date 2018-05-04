Per default a `.duplicacy` repository configuration folder is created in the root of the repository. Or with the `-pref-dir` option that folder can moved to a more appropriate location, but still a `.duplicacy` file which points to that folder is created in the root. 

With the following steps the `.duplicacy` folder can be moved to any desired folder (eg. where the configuration belongs according to the order you established) without the creation of the `.duplicacy` file. 

1. Pick the desired location for the `.duplicacy` folder, this will be your repository root.
2. In this directory create symlinks to the folders you want to include in your backup. On Unix use `ln -s /path_to/existing_folder /target_folder`, on Windows `mklink /D target_folder "C:\path_to\existing_folder\"`. Note that this is the only way to create backups of multiple drives on Windows, by creating symlinks to different drives. This can also make include/exclude patterns configuration a lot simpler, or even unnecessary. 
3. Execute the `init` command in this directory and then the `backup` command. Duplicacy will follow the symlinks. On Windows the `-vss` option works with symlinks and multiple drives.
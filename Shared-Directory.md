It is often convenient to share a directory on the host system with the docker containers, _e.g._, to store Ptolemy models. This will need to be configured in a local settings file, because the location of this directory depends on the layout of the file system on the hosts system.

The `docker-compose-up.sh` script is able to perform simple textual substitutions on the docker-compose file. This is a tad awkward for multiline constructs like volumes, because the script does not adjust the indentation to the context in the YAML file. The safest way is to:

1. Backup `settings-local.sh`
2. Copy `robopop/etc/settings-sample+sharedfolder.sh` to `settings-local.sh`
3. Change the directory names in `settings-local.sh`; be careful not to remove the single quote mark at the end of the line that specifies the target directory (I like the source and target paths to be identical, but this is not required)
4. Re-apply settings from the back-up of `settings-local.sh`

To test whether the volume settings are correct:

1. Create a file `xxx` in the host directory that is specified by the `source` attribute of the `EXTRA_VOLUMES` setting
2. Run the [[Ptolemy GUI]]
3. Open a file selector using **<u>F</u>ile** ▶ **<u>O</u>pen File** and check that `xxx` is visible in the directory that is specified by the `target` directory of the `EXTRA_VOLUMES` setting
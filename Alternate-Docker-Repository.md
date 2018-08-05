If you want to use Ptolemy to load, edit, and run models, then configuring a [[Shared Directory]] will be sufficient. However, if you want to run alternate versions of one or more of the containers, then you will need to use locally built container images or use images that are stored in a different Docker Repository.

To do this, edit `robopop/etc/settings-local.sh` to specify a setting:

* `DOCKER_REPOSITORY=my_repo`

Where `my_repo` is the image prefix you would like to use.
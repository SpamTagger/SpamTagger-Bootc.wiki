There are a few distinct ways to build and maintain custom images with different benefits and limitations in terms of maintainability. Here, we will describe them from simplest (and typically most limited), to the most complicated (and typically most robust option for the long-term).

For information on actually building the images, regardless of the method you are taking, see [this article](https://github.com/SpamTagger/SpamTagger-Bootc/wiki/Building).

## ❗ Before You Go Too Far... ❗

If you feel drawn to build a custom image in order to apply some relatively simple changes to the application, such as adding a custom set of templates to the, you are probably way better off trying to see if there is already a facility in place to support custom files and configurations in the writable filesystem layer.

`/etc/`, `/var` and other directories are writable and you can fairly easily add files to these locations using standard Linux tools without needing to manually build an image, maintain a fork of anything or take on any additional maintenance burden. If there is another simple swap-out of SpamTagger configuration file which is not currently supported by placing it at `/etc/spamtagger/<absolute_path_to_default_file>`, you'd be better to open an issue requesting that this facility be added upstream. Unless such a facility would be outright dangerous, it will probably be accepted.

## 👨‍💻 Swapping Out a Modified SpamTagger Repository 👩‍💻

The simplest way to test a temporary modification to the application code is to build the image locally, but to include your modified application repository instead of the [official repository](https://github.com/SpamTagger/SpamTagger).

* Custom remote - If you include the flag `APP_REPO=https://path.to/your/repo` then this repository will be cloned instead of the official `https://github.com/SpamTagger/SpamTagger` at build time.
* Local repo - If you provide the flag `APP_REPO=local/path` (ie. anything not starting with `http`), then the contents of that folder will be attempted to be used. Note that it must be within the `container` in order to be read and the `container/local_repo` directory is specifically reserved for this purpose in `.gitignore`, so it is recommended that you use this path. The contents of this directory will be copied in during the build instead of cloning anything remotely. 

In either case, your custom application code will be stored at `/usr/spamtagger` instead of the official code and any build scripts within that repo will execute during the build instead of the official ones.

### Limitations

Locally built images can be assembled into a disk image with `just build-disk` and `just vm-disk` so that you can deploy them, however, they don't support `bootc update`, so this image will be frozen in place unless/until you `bootc switch` to an image hosted by an online registry.

You can use this to quickly test a modification, but it is not a way to maintain your own updated fork.

## 🆕 Create a New Container Based On This One 🆕

In the same way that this image builds off of [`debian-bootc-core`](https://github.com/SpamTagger/debian-bootc-core), and that image is based off of the [`<version>-slim`](https://hub.docker.com/_/debian/tags) Debian image, you can create a new image based on this one.

In a Containerfile/Dockerfile, you can start from this one with `FROM: ghcr.io/spamtagger/spamtagger-bootc:<tag>` then apply any changes you would like on top. You can then push the resulting image to a registry and/or consult the `build-disk` and `vm-disk` recipes in the `Justfile` for instructions on how to turn your container into a raw or formatted disk image.

### Limitations

This solution is ideal if you would just like to install an extra package, apply some non-application configurations to the OS, or apply basic application changes which can be easily applied to the existing installation of the official application (eg. by swapping out a specific file, or using `patch` to modify the contents of an existing file). 

This solution is not ideal if you plan to use your own fork of the application. By inheriting from the official image, you'd need to remove the official application and potentially remove traces of unwanted files or configurations that have already been set up.

## 🍴 Forking This Repository 🍴

If you would like to be able to use your own application repository, as with the first option, but you want to be able to continue getting OS updates and being able to update to later versions of your repository with `bootc upgrade`, you would be best to fork this repository.

Doing so will still give you the ability to make non-application changes to the OS as well and this solution ultimately provides the most flexibility for application changes. In the simplest case, you can simply change the default application repository to follow all of the other building steps except to use your repo instead.

### Limitations

This also require the most work to support going forward, since you'll need to port changes from both your fork of this repository and your fork of the application repo. As changes are made upstream for both repos, you will need to rebase both repos too keep up with the churn. This will likely result in eventual conflicts. You'll also need significant understanding of all of the SpamTagger dependencies to make sure that you don't break anything at the OS or application level.
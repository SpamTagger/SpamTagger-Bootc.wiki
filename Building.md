## 🏗️ Building Local Images 🏗️

All of the tools to build [SpamTagger](https://github.com/SpamTagger/SpamTagger) and [SpamTagger Plus](https://github.com/SpamTagger/SpamTagger-Plus) containers and images are public in this repository. This means that anyone is capable of building the containers and images themselves.

## 👷‍♂️ Why Build Your Own Image? 👷‍♀️

There are several reasons why you might want to build the containers and images yourself:

* Verify the integrity of official images - Builds should be entirely reproducible, so if you are to build them on your machine, they should have the same checksums (assuming the SpamTagger-Bootc and SpamTagger(-Plus) repositories are on the same commit).
* Build modified images - If there is an additional package or configuration which you would like to bake into the images, you have the option to modify a local copy of this repository and then follow the instructions below.
* Participate in SpamTagger development - If you wish to contribute changes, then it may be necessary to verify that those changes don't break anything with the build process. You can use this tool to build images with your contributions baked in.
* For fun! - It is just neat to go through the process of building an entire operating system from scratch, even if it only requires a couple of commands to do. Have a look at this repository's source to see what it is doing.

## ✅ Prerequisites ✅

Using this repository to build images requires the following:

- `just` - The main scripting/orchestration tool.
- `bash` - Required for most commands within the `just` scripts.
- GNU core utiliies (especially `sed` and `grep`) - Required to modify template files and take conditional actions.
- `cpp` - Required for preprossor arguments to run different actions for each variant.
- `jq` - Required to parse JSON manifest files.
- `yq` - Required to parse YAML markup files for different images and versions that are available.
- `podman` - Container runtime for running the isolated build processes and including upstream image layers.
- `skopeo` - Required to fetch details from existing images in the registry.
- `podman-machine` (optional) - Only required for building VM disk images and ISOs.

## 👨‍💻 Applying Custom Code 👩‍💻

If you are building an image because you want to incorporate custom changes to the application code, the simplest way to do this is to substitute in you modified [SpamTagger](https://github.com/SpamTagger/SpamTagger) application repository and have the build include it as `/usr/spamtagger` instead. There are two ways to do this:

* Custom remote - If you include the flag `APP_REPO=https://path.to/your/repo` then this repository will be cloned instead of the official `https://github.com/SpamTagger/SpamTagger` at build time.
* Local repo - If you provide the flag `APP_REPO=local/path` (ie. anything not starting with `http`), then the contents of that folder will be attempted to be used. Note that it must be within the `container` in order to be read and the `container/local_repo` directory is specifically reserved for this purpose in `.gitignore`, so it is recommended that you use this path. The contents of this directory will be copied in during the build instead of cloning anything remotely. 

In either case, your custom application code will be stored at `/usr/spamtagger` instead of the official code and any build scripts within that repo will execute during the build instead of the official ones.

## 🔨 Building 🔨

### Clone this Repository

If you have `git`, the simplest way to do this is to run:

```bash
git clone https://github.com/SpamTagger/SpamTagger-Bootc
```

If you don't have `git`, you can click `<> Code` on the [repository homepage](https://github.com/SpamTagger/SpamTagger-Bootc), then `Download ZIP`. Then extract the ZIP file.

### Build a container image

NOTE: If you are going to be running `build-disk` the disk needs to be built by the 'root' user. This means that the container image needs to be accessible to 'root'. If you want to use the upstream container image, you can point to the registry at that time. However, if you want to use a container image built on your own machine, you will need to run `sudo just build-container ...` to add it to the 'root' users container list.
 
To build a container image, run:

```
just build-container $variant $version
```

`$variant` is the product version and can be `spamtagger` or `spamtagger-plus`. Default if omitted: `spamtagger-plus`.

`$version` is the OS version. Default if omitted: `13`.

If successful, this should create the specified image within your local image store. You can check this with:

```bash
podman images
```

which should show the image with each of the version tags, like:

```
REPOSITORY                                 TAG                            IMAGE ID      CREATED        SIZE
localhost/spamtagger-bootc                 spamtagger-plus                12f425636804  2 hours ago    2.76 GB
localhost/spamtagger-bootc                 spamtagger-plus-10             12f425636804  2 hours ago    2.76 GB
localhost/spamtagger-bootc                 spamtagger-plus-10-20250903    12f425636804  2 hours ago    2.76 GB
```

### Run tests

Currently the only tests are for the application's Perl code only, so unless you have modified the container build step to pull from somewhere other than the [official repository](https://github.com/SpamTagger/SpamTagger-Plus) then you shouldn't need to run the tests.

```
just test-container $variant $version $registry
```

See the previous step for `$variant` and `$version` options.

`$registry` is the container registry and can be `localhost`, `ghcr.io/spamtagger` or any other registry with a `/spamtagger-bootc:$variant-$version` image. Default if omitted: `localhost` which is the only option you should choose if you just build the container without pushing it to a registry.

Failures will cause the GitHub workflow to fail as a safeguard against pushing broken images. You can take this under advisement if you are testing changes to the SpamTagger-Plus source.

### Build VM Disk

As noted above, the disk will be built as 'root'. Your user must have 'sudo' permissions and the container image must be in accessible to the 'root' user.

You can build a .img disk image with the following command:

```
just build-disk $variant $version $registry
```

See the previous step for `$variant` and `$version` options.

`$registry` is the container registry and can be `localhost`, `ghcr.io/spamtagger` or any other registry with a `/spamtagger-bootc:$variant-$version` image. Default if omitted: `localhost`.

If you build the container image in the previous step, you can use the image you just built by omitting the `$registry` argument.

If successful, you will find the specified image at `build/disks/$variant-$version.qcow2`.

### Convert to a Different VM Disk Format

You can optionally convert the .img image which was produced in the previous step to QCOW2, VHDX or VMDK with disk image with the following command:

```
just convert-disk $diskformat $variant $version
```

See the `Build VM Disk` step for `$variant` and `$version` options.

`$diskformat` is the output disk format(s) and can be `all`, `vhdx`, or `vmdk`. `all` will produce both the VHDX and VMDK images. Default if omitted: `all`.

If successful, you will find the specified image at `build/disks/$variant-$version.$diskformat`.

### Build an ISO Installer

You can optionally build an [Anaconda](https://github.com/rhinstaller/anaconda)-base ISO installer if you would like to target a hosting environment which does not support `QCOW2`, `AMI`, `OVA` or `VHDX`. If you have not already build a QCOW2 disk image, as instructed in the `Build VM Disk` step, one will be generated automatically before building the ISO. The command to build the ISO is:

`just build-iso $variant $version $registry`

See the `Build VM Disk` step for all argument options.

If successful, you will find the specified ISO image `build/isos/$variant-$version.iso`.

### Bundle VMs

You can optionally bundle VM disk images as they are for release. This simply creates an archive with the relevant disk image format and any other associated files and then create a checksum of that archive. This should be entirely unnecessary, since you will need to extract the archive to use it. The exception is for `AMI` or `OVA` formats, which will build those formats from the `VMDX` images.

You can do this with:

```
just bundle-vm $vmformat $variant $version
```

See the `Build VM Disk` step for `$variant` and `$version` options.

`$vmformat` is the hypervisor target format(s) and can be `all`, `kvm`, `ami`, `ova`, or `vhdx`. Default if omitted: `all`.

If a QCOW2 disk has not been built yet, it will be built from a container on `localhost` (or downloaded from `ghcr.io/spamtagger` if one does not exist locally). Unless the target format is `kvm` then the QCOW2 will automatically be converted to the required disk format. Once the necessary disk format exists, that disk will be combined with the relevant files in `BIB/vm-files/$vmformat` in a ZIP file. A checksum will then be generated for that file.

If successful, you will find the bundled image at `build/bundles/$variant-$version-$vmformat.zip` with the checksum at `build/bundles/$variant-$version-$vmformat.zip.sha256`.
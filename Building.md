# Building Local Images

All of the tools to build [SpamTagger](https://github.com/SpamTagger/SpamTagger) and [SpamTagger Plus](https://github.com/SpamTagger/SpamTagger-Plus) containers and images are public in this repository. This means that anyone is capable of building the containers and images themselves.

## Why build your own?

There are several reasons why you might want to build the containers and images yourself:

* Verify the integrity of official images - Builds should be entirely reproducible, so if you are to build them on your machine, they should have the same checksums (assuming the SpamTagger-Bootc and SpamTagger(-Plus) repositories are on the same commit).
* Build modified images - If there is an additional package or configuration which you would like to bake into the images, you have the option to modify a local copy of this repository and then follow the instructions below.
* Participate in SpamTagger development - If you wish to contribute changes, then it may be necessary to verify that those changes don't break anything with the build process. You can use this tool to build images with your contributions baked in.
* For fun! - It is just neat to go through the process of building an entire operating system from scratch, even if it only requires a couple of commands to do. Have a look at this repository's source to see what it is doing.

## Prerequisites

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

## Building

### Clone this Repository

If you have `git`, the simplest way to do this is to run:

```bash
git clone https://github.com/SpamTagger/SpamTagger-Bootc
```

If you don't have `git`, you can click `<> Code` on the [repository homepage](https://github.com/SpamTagger/SpamTagger-Bootc), then `Download ZIP`. Then extract the ZIP file.

### Build a container image

To build a container image, run:

```
just build-container $variant $version
```

`$variant` is the product version and can be `spamtagger` or `spamtagger-plus`. Default if omitted: `spamtagger-plus`.

`$version` is the CentOS Stream version and can be `10`. Default if omitted: `10`.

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

You can build a QCOW2 disk image with the following command:

```
just build-disk $variant $version $registry
```

See the previous step for `$variant` and `$version` options.

`$registry` is the container registry and can be `localhost`, `ghcr.io/spamtagger` or any other registry with a `/spamtagger-bootc:$variant-$version` image. Default if omitted: `localhost`.

If you build the container image in the previous step, you can use the image you just built by omitting the `$registry` argument.

If successful, you will find the specified image at `build/disks/$variant-$version.qcow2`.

### Convert to a Different VM Disk Format

You can optionally convert a QCOW2 image which was produced in the previous step to VHDX or VMDK with disk image with the following command:

```
just convert-disk $variant $version $diskformat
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
just bundle-vm $variant $version $vmformat
```

See the `Build VM Disk` step for `$variant` and `$version` options.

`$vmformat` is the hypervisor target format(s) and can be `all`, `kvm`, `ami`, `ova`, or `vhdx`. Default if omitted: `all`.

If a QCOW2 disk has not been built yet, it will be built from a container on `localhost` (or downloaded from `ghcr.io/spamtagger` if one does not exist locally). Unless the target format is `kvm` then the QCOW2 will automatically be converted to the required disk format. Once the necessary disk format exists, that disk will be combined with the relevant files in `BIB/vm-files/$vmformat` in a ZIP file. A checksum will then be generated for that file.

If successful, you will find the bundled image at `build/bundles/$variant-$version-$vmformat.zip` with the checksum at `build/bundles/$variant-$version-$vmformat.zip.sha256`.
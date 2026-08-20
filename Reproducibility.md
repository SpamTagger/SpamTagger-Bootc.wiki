## 🚧 Work in Progress 🚧

SpamTagger-Bootc images aim to be **mostly** reproducible. This means that if you run `just build` within this repository then the container image which is produced from this should have a matching Digest checksum as the one built by GitHub.

We are currently still hunting down some additional sources which make this fail in later layers (mostly related to `apt` package installations), so the information below is not yet accurate, but serves as the goal. 

<!--SpamTagger-Bootc images are **mostly** reproducible. This means that if you run `just build` within this repository then the container image which is produced from this should have a matching Digest checksum as the one built by GitHub.-->

## ✅ What is Being Reproduced? ✅

The images draw from three significant components which directly impact the final image:

* The [`debian-bootc-core`](https://github.com/SpamTagger/debian-bootc-core) base image
* The [`SpamTagger`](https://github.com/SpamTagger/SpamTagger) application repository
* This repository

Any change to these three sources will result in a different Digest checksum, both because the actual contents of the image will change, but also because the image will have different labels.

One thing we cannot easily indicate the reproducibility of is the Debian packages which get installed by the application installation script. This script has a simple list of packages to install and when the versions of these packages change, no visible change exists in any of these three sources, but the final image will be different.

Debian packages for the `stable` release don't change often, so the Digest should remain the same for quite a while, but `testing` images may only remain consistent for a day or two.

## ☑️ Steps to Verify ☑️

After you build your image with `just build` you can directly compare the Digest hashes. To get your local Digest hash, run:

```
podman image inspect --format '{{.Digest}}' spamtagger-bootc:spamtagger-13
```

To get the Digest hash of the official version, run:

```
skopeo inspect --format '{{.Digest}}' docker://ghcr.io/spamtagger/spamtagger-bootc:spamtagger-13
````

If they don't match, you can compare the images labels which include the version and date of each of the three primary components.:

* `org.spamtagger.application.digest` - The Git hash of the most recent commit from the application repository
* `org.spamtagger.application.date` - The datestamp of the most recent Git commit for the application repository
* `org.spamtagger.base.digest` - The digest hash of the source image
* `org.spamtagger.base.date` - The `org.opencontainers.images.created` datestamp of the source image
* `org.spamtagger.builder.digest` - The Git hash of this repository's latest commit
* `org.spamtagger.builder.date` - The datestamp of this repository's latest commit

You can find these labels for the upstream image by searching it's tag with `skopeo` with:

```
skopeo inspect --format '{{.Labels}}' docker://ghcr.io/spamtagger/spamtagger-bootc:spamtagger-13
```

The most recent of these three dates gets used as the `org.opencontainers.images.created` label from the whole image. This allows for reproducible images with matching Digest hashes so long as all three versions match (ie. it is not poisoned by a timestamp from build time, which would otherwise make all builds unique) while also having a semantically useful date (ie. where it is possible to reconstruct which versions were available at that point in time).

## ‼️ Limitations ‼️

There are two primary factors that are not captured by the image labels which might erroneously suggest that the official image has been altered.

### Debian Packages

The `debian-bootstrap/install.sh` script which is executed from within the application repository installs packages from the Debian repository. The versions that get installed are not reflected in any of the three primary sources discussed. You will get a different Digest hash if any of these packages have been updated since the upstream version was built.

You can inspect this by checking for the versions of all of these packages installed in your image vs. the official image. However, this can at most confirm these differences are one potential explanation for why the Digest hash is different, but it cannot show that the image isn't altered in other ways.

For the `stable` release, packages should not change very often and so the Digest hash should remain consistent for quite a while. The `testing` release changes much more often and may not match after the next day, or sooner.

The solution to this would be to for us to update the install script to only install specific versions of packages and to break if that package is no longer available. We would then need to update the package version requirements before it would build again. This should provide consistent reproducibility, but would make maintenance more onerous and slow down updates.

## Local Repo Modifications

Since only the latest commits are logged as labels, untracked changes in your builder or application repositories can result in a different Digest hash if it impacts the final image. You should not expect reproducibility if you are not with clean Git trees for either.
 
If you use the `APP_REPO` argument to build from a different application source, the hash and date of that repository's last commit will be used, so you should see this reflected in the labels (it will show 'null' for each if a local path without a `.git` directory is found).

We could formalize this by adding additional labels if either tree is dirty or if you are using a custom `APP_REPO` in order to explain the lack of reproducibility despite the other labels potentially matching. However, these labels could easily be omitted by local changes, so the responsibility is left to the user to verify that they aren't doing anything to intentionally break reproducibility.
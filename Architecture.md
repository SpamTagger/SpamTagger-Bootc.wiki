## 🧩 What is SpamTagger-Bootc Made From? 🧩

SpamTagger-BootC starts with the "slim" version of the relevant Debian container with only the bare minimum set of additional tools layered on top to create a [BootC-compatible container image](https://github.com/SpamTagger/debian-bootc-core). Despite best efforts, this grows the ~80MB slim image to roughly 1.5GB since it requires the addition of the Linux kernel, the SystemD init system, and a huge array of additional system libraries and services.

This project then tries to add on only the packages explicitly needed by [any SpamTagger](https://github.com/SpamTagger/SpamTagger-Bootc/blob/main/container/build_files/packages) as well as packages specific to the specific version of SpamTagger being built. The actual SpamTagger applications get installed by executing the relevant [bootstrap script](https://github.com/SpamTagger/SpamTagger/blob/main/debian-bootstrap/install.sh) which can also be used to install SpamTagger on any other generic Debian system (only the BootC appliances or officially supported).

The official images get signed and uploaded to the [GitHub Container Registry](https://github.com/spamtagger/SpamTagger-Bootc/pkgs/container/spamtagger-bootc) and the official VM images are then built from those.

## 🧑‍🔧 Technical Details 🧑‍🔧

SpamTagger images:

1. are defined via `images.yaml` with key "static" inputs required for a build (some tags and labels are generated or inspected).
2. use `just` recipies to manage the build related functions, providing the same local build commands as are used in CI.
3. use Podman's native C pre-processor (CPP) support for flow control (generation of a container file from `Containerfile`) instead of entirely static definitions in one or more `Containerfile`.
4. use devcontainer for a consistent build environment both locally and in CI

`images.yaml` uses anchors and aliases to build different images and tags from common components. A hint to see the expanded contents:

```
yq -r "explode(.)|.images" images.yaml
```

SpamTagger will primarily build two images:

- one for [SpamTagger](https://github.com/SpamTagger/SpamTagger), the direct successor to MailCleaner which retains a WebUI and other more complex features.
- and eventually one for [SpamTagger Core](https://github.com/SpamTagger/SpamTagger-Core), the simplified, commandline-only hard fork

Each of those is tagged at runtime with the version of Debian which it is based upon as well as a timestamp. This allows users to track a different life-cycle:

- tracking `spamtagger` will ensure that you always update to the latest, including across OS upgrades.
- tracking `spamtagger-13` will ensure that you have the latest version built on Debian 13, but not any future releases tagged as `spamtagger-14`.
- tracking `spamtagger-13-20250801` will ensure that you never update past that specific release.

In the future, additional tags for testing experimental feature branches.

## 🏗️ How Are The Images Built 🏗️

Official images are built using GitHub Actions. All of the recipes to do so are public here.

This involves fetching the upstream Debian container, creating a development container with it, applying all necessary changes via Bash scripts, then outputting the final image as a signed artifact and uploading to GitHub. VM images are also be built using this repo and get uploaded to the cloud host.

These steps should be transferable to any Linux system with the necessary tools and final artifacts with identical inputs should produce identical final images (this is tricky, since build flags, upstream container versions, and many other factors can drift, but we aim to make the builds easier to reproduce and will provide verification instructions when available.

## 👷‍♂️ Building Your Own Image 👷‍♀️

If you'd like to actually build your own image, either to verify the image integrity or because you have changes you would like to make, we have a [Building](https://github.com/SpamTagger/SpamTagger-Bootc/wiki/Building) document to help you get started.
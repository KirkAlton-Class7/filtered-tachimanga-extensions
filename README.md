# Keiyoushi Extensions

### Please give the repo a :star:

| Build | Need Help? |
|-------|---------|
| [![CI](https://github.com/keiyoushi/extensions-source/actions/workflows/build_push.yml/badge.svg)](https://github.com/keiyoushi/extensions-source/actions/workflows/build_push.yml) | [![Discord](https://img.shields.io/discord/1193460528052453448.svg?label=discord&labelColor=7289da&color=2c2f33&style=flat)](https://discord.gg/3FbCpdKbdY) |

## Usage
**If you are new to repository/extensions, please read the [Keiyoushi Getting Started guide](https://keiyoushi.github.io/docs/guides/getting-started#adding-the-extension-repo) first.**

* You can add our repo by visiting the [Keiyoushi Website](https://keiyoushi.github.io/add-repo)
* Otherwise, copy & paste the following URL: https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.min.json

### Source Code

https://github.com/keiyoushi/extensions-source

### Report issues

https://github.com/keiyoushi/extensions-source/issues/new/choose

### Others
If you're not using any of the above fork then manually download and update extensions from [the listing page](https://keiyoushi.github.io/extensions/)

## Personal catalog branch

`kirk-alton` starts from the `upstream-sync` catalog snapshot. Its filter rewrites `index.json` and `index.min.json`, omitting entries marked `nsfw: 1` and removing their referenced APKs and source icons.

| Source branch | How the filter finds the catalog |
| --- | --- |
| [upstream-sync filter](https://github.com/KirkAlton-Class7/filtered-tachimanga-extensions/blob/2970e2ce696fb7f149df71d82832eadf38c01dd7/filter_nsfw_extensions.py) | Runs beside the indexes at the repository root. This is the implementation on `kirk-alton`. |
| [main filter](https://github.com/KirkAlton-Class7/filtered-tachimanga-extensions/blob/5f9769559ea64905e074af5ab6e0c0a1f95550ba/.github/scripts/filter_nsfw_extensions.py) | Runs from `.github/scripts/` and searches parent directories for `index.json`. |

The branches retain their separate index revisions so this documentation can evolve independently of catalog updates. The [catalog baseline](rikb/evidence/catalog-filter.yaml) pins both scripts and indexes. Installation links above point to the upstream catalog.

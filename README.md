#### ⚠️ Do not download APKs or modules from random websites you find on Google, as they may be dangerous and because providers impersonate Reseam and anddea. Please build your application from official sources or use open source builders like this one.

# Welcome to my Reseam Builder!
[![CI](https://github.com/imnathanzero/revanced-module-builder/actions/workflows/ci.yml/badge.svg?event=schedule)](https://github.com/imnathanzero/revanced-module-builder/actions/workflows/ci.yml)
[![GitHub License](https://img.shields.io/github/license/peternmuller/revanced-morphe-builder?logo=gnu&label=License&link=https%3A%2F%2Fgithub.com%2Fpeternmuller%2Frevanced-morphe-builder%2Fblob%2Fmain%2FLICENSE)](https://github.com/peternmuller/revanced-morphe-builder/blob/main/LICENSE)

This Reseam builder generates both APKs and [Magisk](https://github.com/topjohnwu/Magisk)/[KernelSU](https://github.com/tiann/KernelSU) modules with [Reseam](https://github.com/Reseam) and [anddea](https://github.com/anddea/revanced-patches) patches for YouTube and YouTube Music.

#### **Get the latest CI release [here](https://github.com/imnathanzero/revanced-module-builder/releases/latestt)!**

## Installation
### Root users
- Download the ZIP files you want to flash from the [releases page](https://github.com/imnathanzero/revanced-module-builder/releases/latest).
- (Optional) Use [zygisk-detach](https://github.com/j-hc/zygisk-detach) to detach YouTube and YouTube Music from the Play Store.
- Enjoy!

## Building Locally
### On Linux (x86_64)
Requires `jq`, `zip`, `java` (17+), and `x86_64` Linux (or a locally built `reseam` binary on `PATH` for other architectures).
```bash
./build.sh
```

## Credits
- [j-hc](https://github.com/j-hc) for creating this amazing builder.
- [peternmuller](https://github.com/peternmuller) for base builder repo.
- [anddea](https://github.com/anddea) and the [Reseam](https://github.com/Reseam) team for their patches and patcher!

# Config

Adding another app is as easy as this:
```toml
[Some-App]
apkmirror-dlurl = "https://www.apkmirror.com/apk/inc/app"
```

## More about other options:

There exists an example below with all defaults shown and all the keys explicitly set.  
**All keys are optional** (except download urls) and are assigned to their default values if not set explicitly.  

```toml
parallel-jobs = 1                    # amount of cores to use for parallel patching, if not set $(nproc) is used
compression-level = 9                # module zip compression level
dpi = "nodpi anydpi 120-640dpi"      # dpi packages to be searched in order. default: "nodpi anydpi"

patches-source = "Reseam/patches"    # where to fetch patches bundle from. default: "Reseam/patches"
cli-source = "Reseam/reseam"         # where to fetch cli from. default: "Reseam/reseam"
# options like cli-source can also be set per app
rv-brand = "Reseam"                  # brand name used in output filenames and module metadata. default: "Reseam"

patches-version = "v1.9.0-dev.3"     # 'latest', 'dev', or a version tag. default: "latest"
cli-version = "v1.3.1"               # 'latest', 'dev', or a version tag. default: "latest"

[Some-App]
app-name = "SomeApp" # if set, release name becomes SomeApp instead of Some-App. default is same as table name, which is 'Some-App' here.
enabled = true       # whether to build the app. default: true
build-mode = "apk"   # 'both', 'apk' or 'module'. default: apk
trust = ""           # optional Ed25519 public key hex to pin the bundle signer; auto-read from the bundle if omitted

# 'auto' option gets the latest possible version supported by all the included patches
# 'latest' gets the latest stable without checking patches support.
# whitespace seperated list of patches to exclude. default: ""
version = "auto"     # 'auto', 'latest' or a version number (e.g. '21.39.525'). default: auto

# optional args to be passed to reseam patch. can be used to set patch options
# multiline strings in the config is supported
patcher-args = """\
  --option 'Theme.darkThemeColor=#FF0F0F0F' \
  --option 'Some Patch.someKey=value' \
  """

excluded-patches = """\
  'Some Patch' \
  'Some Other Patch' \
  """

included-patches = "'Some Patch'"                          # whitespace seperated list of non-default patches to include. default: ""
include-stock = "merged"                                   # 'merged', 'split' or 'disable'. default: merged
exclusive-patches = false                                  # exclude all patches by default (--preset none). default: false

apkmirror-dlurl = "https://www.apkmirror.com/apk/inc/app"
# direct download url. the url must point to an apk file with name format shown in this example
direct-dlurl = "https://website/com.google.android.youtube-20.40.45-all.apk"

module-prop-name = "some-app-module"                       # module prop name.
dpi = "360-480dpi"                                         # used to select apk variant from apkmirror. default: nodpi
arch = "arm64-v8a"                                         # 'arm64-v8a', 'arm-v7a', 'all', 'both'. 'both' downloads both arm64-v8a and arm-v7a. default: all
```

> [!WARNING]
> When a patch name itself contains a single quote, double it inside the string (e.g. 'Hide ''Get Music Premium''').
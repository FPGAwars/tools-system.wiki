[![](https://github.com/FPGAwars/tools-system/raw/master/wiki/Logos/apio-tool-system-banner.svg)](https://github.com/FPGAwars/tools-system/wiki)


## Manual Building

* Build:

```
bash build.sh linux_x86_64
```

* Clean:

```
bash clean.sh linux_x86_64
```

Target architectures:
* linux_x86_64
* linux_i686
* linux_armv7l
* linux_aarch64
* windows_x86
* windows_amd64
* darwin
* darwin_arm64

Final packages will be deployed in the **\_packages/build_ARCH/** directories.

NOTE: *libftdi* and *libusb* libraries are generated for each architecture. In order to obtain a static *libusb* library, *udev* has been disabled.

-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)
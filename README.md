# meta-rockchip

Yocto BSP layer for the Rockchip SOC boards
  - wiki <http://opensource.rock-chips.com/wiki_Main_Page>.

This README file contains information on building and booting the meta-rockchip BSP layers.

Please see the corresponding sections below for details.

## Dependencies

This layer depends on:

* URI: git://git.yoctoproject.org/meta-yocto
* branch: wrynose

* URI: git://git.openembedded.org/openembedded-core
* branch: wrynose

* URI: git://git.openembedded.org/meta-openembedded
* layers: meta-oe
* branch: wrynose

## Table of Contents

I. Configure yocto/oe Environment

II. Building meta-rockchip BSP Layers

III. Booting your Device

IV. Tested Hardwares

V. Supporting new Machine

### I. Configure yocto/oe Environment

In order to build an image with BSP support for a given release, you need to download the corresponding layers described in the "Dependencies" section.

To enable a particular machine, you need to add a MACHINE line naming the BSP to the local.conf file:

```makefile
  MACHINE = "xxx"
```

All supported machines can be found in meta-rockchip/conf/machine.

And skip a few patch checks:
```makefile
  WARN_QA:remove = "patch-fuzz"
  ERROR_QA:remove = "patch-status"
```

### II. Building meta-rockchip BSP Layers

You should then be able to build a image with "rockchip-image" enabled in the local.conf file:

```makefile
INHERIT:append = " rockchip-image"
```

```shell
$ bitbake core-image-minimal
```

At the end of a successful build, you should have an .wic image in `/path/to/yocto/build/tmp/deploy/images/<MACHINE>/`, also with an rockchip firmware image: `update.img`.

### III. Booting your Device

Under Linux, you can use upgrade_tool: <http://opensource.rock-chips.com/wiki_Upgradetool> to flash the image:

1. Put your device into rockusb mode: <http://opensource.rock-chips.com/wiki_Rockusb>

2. If it's maskrom rockusb mode, try to enter miniloader rockusb mode:

```shell
$ sudo upgrade_tool db <IMAGE PATH>/loader.bin
```

3. Flash the image (wic image or rockchip firmware image)

```shell
$ sudo upgrade_tool wl 0 <IMAGE PATH>/<IMAGE NAME>.wic # For wic image
```

```shell
$ sudo upgrade_tool uf <IMAGE PATH>/update.img # For rockchip firmware image
```

### IV. Tested Hardwares

The following undergo regular basic testing with their respective MACHINE types.

* rk3588 evb board

### V. Supporting new Machine

To support new machine, you can either add new machine config in meta-rockchip/conf/machine, or choose a similar existing machine and override it's configurations in local config file.

In general, a new machine needs to specify it's u-boot config, kernel config, kernel device tree and wifi/bt firmware:

For example:

```makefile
KBUILD_DEFCONFIG = "rk3326_linux_defconfig"
KERNEL_DEVICETREE = "rockchip/rk3326-evb-lp3-v10-linux.dtb"
UBOOT_MACHINE = "evb-rk3326_defconfig"
RK_WIFIBT_RRECOMMENDS = " \
        rkwifibt-firmware-ap6212a1-wifi \
        rkwifibt-firmware-ap6212a1-bt \
        brcm-tools \
"
```

If you want to use your own local u-boot and kernel sources, a simple way is to override related configurations in local config file.

For example using the kernel/ and u-boot/ in the same directory of meta-rockchip:

```makefile
# build/conf/local.conf
PREFERRED_VERSION_linux-rockchip := "6.1%"
PREFERRED_VERSION_linux-libc-headers := "6.1-custom%"

SRC_URI:linux-rockchip = " \
        git://${TOPDIR}/../kernel;protocol=file;usehead=1 \
        file://cgroups.cfg \
"
SRCREV:linux-rockchip = "${AUTOREV}"
KBRANCH = "HEAD"

SRC_URI:linux-libc-headers = " \
        git://${TOPDIR}/../kernel;protocol=file;usehead=1 \
"
SRCREV:linux-libc-headers = "${AUTOREV}"

SRC_URI:u-boot-rockchip = " \
        git://${TOPDIR}/../u-boot;protocol=file;usehead=1 \
        git://${TOPDIR}/../rkbin;protocol=file;usehead=1;name=rkbin;branch=HEAD;destsuffix=rkbin \
"
SRCREV:u-boot-rockchip = "${AUTOREV}"
SRCREV_rkbin:u-boot-rockchip = "${AUTOREV}"
```

## Proprietary codecs

The Chromium recipe from meta-browser supports a `proprietary-codecs`
PACKAGECONFIG option (ffmpeg_branding="Chrome", H.264/AAC). It is
disabled by default, so Chromium builds the open-codec flavor
(VP8/VP9/Opus/AV1; V4L2 H.264 hw decode still works, but there is no
H.264/AAC demux/parse support so most MP4/HLS streams will not play).

To enable the proprietary codecs, e.g. in your distro or local.conf:

    PACKAGECONFIG:append:pn-chromium-ozone-wayland = " proprietary-codecs"
    PACKAGECONFIG:append:pn-chromium-x11 = " proprietary-codecs"

Note: H.264/AAC are patent-encumbered; products shipped with the
proprietary codecs enabled require the corresponding patent licenses
(e.g. Via LA) obtained by the product vendor.

## Maintainers

* Jeffy Chen `<jeffy.chen@rock-chips.com>`

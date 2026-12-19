# fastfetch for BlackBerry 10 (QNX 8.0 armle-v7)

Genuine upstream **[fastfetch](https://github.com/fastfetch-cli/fastfetch)** 2.66.1 ported to BlackBerry 10 / QNX Neutrino 8.0 (armle-v7, BerryCore GCC 9.3.0).

The source tree is upstream fastfetch 2.66.1 with `bb10-qnx.patch` applied (QNX platform backend + minimal BB10 libc compatibility). Prebuilt binary: `prebuilt/fastfetch`.

## Changes on top of upstream 2.66.1

- `bb10-qnx.patch` (`diff -ruN fastfetch-2.66.1 fastfetch-2.66.1-qnx`)
- QNX platform detection (syspage CPU/RAM, procfs processes/uptime, statvfs disk, getifaddrs local IP, uname OS)
- QNX logo
- `src/common/impl/bb10_compat.c`: `getline`, `openat`, `vasprintf`, `memmem` for BB10 QNX 8.0 libc
- `packages.c` / `io_unix.c`: BB10 `struct stat` (`st_mtime`), `stat()` instead of `fstatat()`/`fdopendir()`
- Build with `-Dstatic_assert=_Static_assert` (BB10 GCC 9.3 headers)

## Build

Requires upstream fastfetch 2.66.1 source, BerryCore GCC 9.3.0 QNX toolchain, CMake >= 3.21, and Python 3.

```sh
# 1. get upstream 2.66.1
curl -L https://api.github.com/repos/fastfetch-cli/fastfetch/tarball/2.66.1 | tar xz
mv fastfetch-cli-fastfetch-* fastfetch-2.66.1
cd fastfetch-2.66.1
patch -p1 < ../bb10-qnx.patch
```

Configure with `CMAKE_SYSTEM_NAME=QNX` and the BerryCore `arm-blackberry-qnx8eabi-gcc` compiler (see `qnx-bb10.cmake`), with:

```
-DENABLE_LTO=OFF -DENABLE_LUA=OFF -DENABLE_QUICKJS=OFF -DENABLE_ZLIB=OFF -DENABLE_LIBZFS=OFF \
-DENABLE_ELF=OFF -DENABLE_DBUS=OFF -DENABLE_SQLITE3=OFF -DENABLE_RPM=OFF -DENABLE_PCI_MEMORY=OFF \
-DENABLE_IMAGEMAGICK7=OFF -DENABLE_IMAGEMAGICK6=OFF -DENABLE_CHAFA=OFF -DENABLE_GIO=OFF -DENABLE_DCONF=OFF -DENABLE_EET=OFF \
-DENABLE_XRANDR=OFF -DENABLE_XCB_RANDR=OFF -DENABLE_WAYLAND=OFF -DENABLE_EGL=OFF -DENABLE_GLX=OFF -DENABLE_X11=OFF -DENABLE_XCB=OFF \
-DENABLE_OPENCL=OFF -DENABLE_VULKAN=OFF -DENABLE_PULSE=OFF -DENABLE_DDCUTIL=OFF -DENABLE_LIBPCI=OFF -DENABLE_DRM=OFF \
-DENABLE_VADRM=OFF -DENABLE_VAX11=OFF -DENABLE_VDPAU=OFF -DENABLE_FREETYPE=OFF -DENABLE_THREADS=ON \
-DBUILD_FLASHFETCH=OFF -DSET_TWEAK=OFF
```

Then `make -j4`, strip with `arm-blackberry-qnx8eabi-strip --strip-all`, and set ELF `e_flags |= EF_ARM_HASENTRY` (`0x2`), required by the BB10 `/proc/boot/pathtrust` loader.

## Install / run on device

```sh
cp fastfetch /accounts/1000/shared/misc/berrycore/bin/fastfetch
chmod 755 /accounts/1000/shared/misc/berrycore/bin/fastfetch
# with BerryCore env.sh sourced:
fastfetch
```

Sample output on Z30 (BB10 10.3.3.3216):

```
OS: QNX SDP 8.0 ...
Host: MSM8960AB_CS_PVS3_ASTRO_Rev:18
Kernel: QNX 8.0.0
Uptime: ...
CPU: QCT Krait (MP) (2) @ 1.73 GHz
Memory: ... / 2.00 GiB
Disk (/): ... - qnx6
Local IP (bcm0): 192.168.1.210/24
Local IP (ncm0): 169.254.0.1/30
```

## License

MIT (upstream fastfetch).

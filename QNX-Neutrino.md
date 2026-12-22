### Configurations

Version | Compilers | Status | Tests
--------|-----------|--------|------
6.5.0 (x86)          | QCC 4.4.2    | Compiled | Passed
8.0.0 (x64, AArch64) | QCC 12.2.0   | Compiled | Passed
8.0.0 (x64, AArch64) | Clang 22.1.8 | Compiled | Passed

### About

_QNX Neutrino_ is a _BlackBerry_'s real-time proprietary operating system. There are multiple versions with various degree of availability for non-commercial users:

- Version 6 (Neutrino) is claimed to be POSIX-compatible. You can download bootable ISO from the official [download center](http://www.qnx.com/download/). It has evaluation period or you can get free non-commercial license (requires registration at the _QNX_ portal).
- Version 7 required special application for non-commercial or educational usage. It does not provide boot images, hence, some knowledge is required to build one.
- Version 8 became available, including _QEUMU_ and _Raspberry Pi) boot images, under the [QNX Everywhere](https://qnx.software/en/developers/get-started/qnx-everywhere) program for non-commercial usage since the end of 2025.

### Installation

_QNX Neutrino_ has _GCC_ and a frontend called _qcc_. They can be installed from bootable ISO (not all bootable ISOs may contain compilers, check before downloading). Newer versions of _QNX_ include also _Clang_ builds.

**Version 6**

You can install binary packages from the _NetBSD_ repository, [read more](http://community.qnx.com/sf/wiki/do/viewPage/projects.pkgsrc/wiki/BinaryPackages) about how to do it. Note that you should use bootstrap _pkgsrc_ archive from the repository root directory directly, because posted on the wiki above differs in version from the repository itself, so it will refuse to install packages.

**Note**: Packages from _NetBSD_ were moved to [archive](https://archive.netbsd.org/).

If you experience problems with certificates while using SSL-encrypted web protocols (i.e. https), you should install `mozilla-rootcerts` package and follow instructions on the screen after installation.

To enable _SSH_ on _QNX_ 6.5 you need to generate keys:
```
ssh-keygen -t rsa -f /etc/ssh/ssh_host_key -b 1024
ssh-keygen -t rsa -f /etc/ssh/ssh_host_rsa_key
ssh-keygen -t dsa -f /etc/ssh/ssh_host_dsa_key
```
Then add a user and start _SSH_ with `/usr/sbin/ssh`.

You may experience a problem running the binary tree test due to a _GCC_ bug. Please refer to the [[Solaris|Solaris]] page to get a point on how to overcome it.

**Version 8**

The easiest way is to get a _Quick Start Target Image (QSTI)_ with development environment for _QEMU_ (x86_64) or for _Raspberry Pi_ (AArch64), refer to the [official guide](https://www.qnx.com/developers/docs/qnxeverywhere/introduction.html). While it requires the installation of _QNX Software Center_ which is available under _Windows_ and _Linux_, the downloaded images themselves can be also used on _macOS_.

_QSTI_ only provides _Clang_ builds; for _QCC_ builds, the cross-compiler toolchain from _QNX Software Development Platform (SDP)_ is required. It also comes from the software center, and can be used in a _Docker_ container on any platform:
```
docker run -it -v ./qnx-linux-sdp:/root --platform linux/amd64 ubuntu:24.04 bash
```
This assumes that the mounted host directory `qnx-linux-sdp` contains downloaded installer of _QNX SDP_ for _Linux_, and the same folder will contain license data and installed toolchains. This directory can be reused under different compatible image.

**Note**. License data is required in order to run _QCC_, it would refuse to compile.

Next, inside the container: install software center, write your _QNX_ account credentials in `qsc.options`, provide your license key from the _QNX_ account, and install the toolchains: 

```
apt update
apt install -y cmake git

/root/qnx-setup-2.0.4-202501021438-linux.run force-override disable-auto-start agree-to-license-terms /root/qnx

cat > /root/qsc.options <<EOF
-myqnx.user=<user_email>
-myqnx.password=<user_password>
EOF

chmod 600 /root/qsc.options
cd /root/qnx/qnxsoftwarecenter

./qnxsoftwarecenter_clt @/root/qsc.options -syncLicenseKeys
./qnxsoftwarecenter_clt @/root/qsc.options -addLicenseKey "<LICENCE_KEY>" -listLicenseKeys
./qnxsoftwarecenter_clt @/root/qsc.options -mirrorBaseline qnx800
./qnxsoftwarecenter_clt @/root/qsc.options -destination /root/qnx800 -installBaseline com.qnx.qnx800
```

To cross-compile the library and tests in the container:

- Activate _SDP_ environment:
  ```
  source /root/qnx800/qnxsdp-env.sh
  ```
- Use provided toolchain file to configure the build:
  ```
  cmake -DCMAKE_TOOLCHAIN_FILE=<path_to_library>/platforms/qnx-qcc/qnx.cmake -DQNX_ARCH=<target_arch> <path_to_library>
  ```
  where `QNX_ARCH` must be set to `x86_64` or `aarch64le`.

The binaries can be copied to a live system for testing.

### QEMU

**Version 6**

_QNX_ for _x86_ can be easily run in _QEMU_: make sure to use older chipset profile like `pc` with `i440FX` and a single _CPU_ core; for networking, `e1000` card should work. See an example command below:
```
qemu-system-i386 -m 1024 -M pc \
  -drive media=cdrom,if=none \
  -drive file=qnx.qcow2 \
  -nic user,model=e1000,hostfwd=tcp::10022-:22
```

**Version 8**

From the unpacked `qemu` directory from downloaded image archive:
```
qemu-system-x86_64 \
    -accel tcg,thread=multi \
    -cpu max \
    -smp 4 \
    -m 4G \
    -kernel output/ifs.bin \
    -drive file=output/disk-qemu.vmdk,format=vmdk,if=ide \
    -netdev user,id=net0,hostfwd=tcp:127.0.0.1:2222-:22 \
    -device virtio-net-pci,netdev=net0 \
    -device virtio-rng-pci \
    -display none \
    -vga none \
    -serial mon:stdio
```

It provides text login version into the system through the terminal. In case graphical desktop is needed, OpenGL-capable backend for _QEMU_ is required (you may need to build it yourself or find pre-build packages like `qemu-virgl` from _Homebrew_ on _macOS_). See [QSTI Guide](https://www.qnx.com/developers/docs/qnxeverywhere/com.qnx.doc.target_images/topic/qsti_qemu/additional_specs.html) on how to configure _QEMU_ for _QNX_, including screen resolution. Use `root` user with password `root` for privileged access, or `qnxuser` user with `qnxuser` password for normal access, i.e. over _SSH_.

To run cross-compiled by `QCC` binaries, runtime libraries and linker are required and can be installed using `apk` package manager:
```
apk add qnx-gcc-libs qnx-gcc
```
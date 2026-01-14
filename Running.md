## Running RVVM

### Emscripten online demo (Very slow due to lack of JIT):

[![Demo](https://img.shields.io/badge/Check%20it%20out-WASM%20Demo-red?style=for-the-badge)](https://lekkit.github.io/test/index.html)

### Running natively
Example: Launches a dual-core VM with 2 GiB of RAM, 1280x720 display.

Runs OpenSBI + U-Boot firmware, Arch RISC-V guest. Forwards host `127.0.0.1:2022` into guest SSH port.
```sh
rvvm fw_payload.bin -i archriscv.img -m 2G -smp 2 -res 1280x720 -portfwd tcp/127.0.0.1:2022=22
```

Be aware that default 256M of guest RAM may not be enough for complex guests, like Ubuntu.

Extended help:
```sh
Usage: rvvm <firmware> [-m 256M] [-k kernel] [-i drive.img] ...

    <firmware>       Initial M-mode firmware (OpenSBI [+ U-Boot], etc)
    -k, -kernel ...  Optional S-mode kernel payload (Linux, U-Boot, etc)
    -i, -image  ...  Attach preferred storage image (Currently as NVMe)
    -m, -mem 1G      Memory amount, default: 256M
    -s, -smp 4       Cores count, default: 1
    -rv32            Enable 32-bit RISC-V, 64-bit by default
    -riscv_aia       Enable RISC-V AIA (IMSIC + APLIC), defaults to PLIC
    -cmdline    ...  Override payload kernel command line
    -append     ...  Modify payload kernel command line
    -res 1280x720    Set display(s) resolution
    -poweroff_key    Send HID_KEY_POWER instead of exiting on GUI close
    -portfwd 8080=80 Port forwarding (Extended: tcp/127.0.0.1:8080=80)
    -vfio_pci   ...  PCI passthrough via VFIO (Example: 00:02.0), needs root
    -nvme       ...  Explicitly attach storage image as NVMe device
    -ata        ...  Explicitly attach storage image as ATA (IDE) device
    -nogui           Disable display GUI
    -nonet           Disable networking
    -serial     ...  Add more serial ports (Via pty/pipe path), or null
    -dtb        ...  Pass custom Device Tree Blob to the machine
    -dumpdtb    ...  Dump auto-generated DTB to file
    -v, -verbose     Enable verbose logging
    -h, -help        Show this help message
```

Testing or debugging features:
```sh
    -noisolation                   Disable seccomp/pledge isolation
    -nojit                         Disable RVJIT (For rvvm debug, slow!)
    -rvjit_harvard                 Strict instruction cache flush checks (For guest debug, slow!)
    -rvjit_disable_rwx             Force W^X JIT heap allocation
    -rvjit_force_bmi2 [true/false] Force enable/disable BMI2 x86 extensions
    -jitcache 64M                  Per-core JIT cache size (Scales with guest RAM by default)
    -sv48                          Enable SV48 MMU pagetable scheme
    -sv57                          Enable SV57 MMU pagetable scheme
```

### Exiting

Pressing `Ctrl+A; X` over the terminal should exit RVVM immediately. It also exits upon closing a GUI window, unless `-poweroff_key` argument has been passed, which will cause RVVM to instead send a graceful poweroff request to the guest upon window close.

## Recommended VM firmware

### Running generic distro images via U-Boot

For most generic distro images, EFI firmware is needed. U-Boot works as EFI implementation, and additionally supports `extlinux` scripts.

U-Boot runs in S-mode, thus it has to be used with an M-mode SBI implementation (OpenSBI, aka `fw_jump.bin`). The result is often combined into a single firmware file `fw_payload.bin`.

Latest recommended EFI firmware: [fw_payload.bin](https://github.com/LekKit/archriscv-scriptlet/releases/download/2026.01/fw_payload.bin)

```sh
rvvm fw_payload.bin -i distro_image.img -m 2G
```

### Running kernel payloads manually

Some users may wish to directly run a static Linux kernel payload via `-k` argument. It does still require OpenSBI, which may be either taken from their upstream release or downloaded here: [fw_jump.bin](https://github.com/LekKit/patches-misc/releases/download/rvvm-uboot-2024.7/fw_jump.bin)

```sh
rvvm fw_jump.bin -k linux_6.10 -i rootfs.img
```

## Recommended OS images

#### Arch RISC-V: [archriscv-2026-01-07-4g.zip](https://github.com/LekKit/archriscv-scriptlet/releases/download/2026.01/archriscv-2026-01-07-4g.zip)
```sh
unzip archriscv-2026-01-07-4g.zip && rm archriscv-2026-01-07-4g.zip

rvvm fw_payload.bin -i archriscv-2026-01-07-4g.img -m 2G
```
Credentials: `root`:`riscv`


#### Debian installer: [debian-testing-riscv64-netinst.iso](https://cdimage.debian.org/cdimage/weekly-builds/riscv64/iso-cd/debian-testing-riscv64-netinst.iso)

You will need additional disk image to install Debian on.
```sh
truncate debian-riscv64.img -s 16G

rvvm fw_payload.bin -i debian-testing-riscv64-netinst.iso -i debian-riscv64.img -s 2 -m 2G
```


#### Ubuntu: [ubuntu-25.04-preinstalled-server-riscv64.img.xz](https://cdimage.ubuntu.com/releases/25.04/release/ubuntu-25.04-preinstalled-server-riscv64.img.xz)
```sh
xz -d ubuntu-25.04-preinstalled-server-riscv64.img.xz

rvvm fw_payload.bin -i ubuntu-25.04-preinstalled-server-riscv64.img -m 2G -s 4
```

Credentials: `ubuntu`:`ubuntu`. This image is pretty bloated, thus boots somewhat slowly.


#### FreeBSD: [FreeBSD-14.1-STABLE-riscv-riscv64.raw.xz](https://download.freebsd.org/snapshots/VM-IMAGES/14.1-STABLE/riscv64/Latest/FreeBSD-14.1-STABLE-riscv-riscv64.raw.xz)
```
xz -d FreeBSD-14.1-STABLE-riscv-riscv64.raw.xz

rvvm fw_payoad.bin -i FreeBSD-14.1-STABLE-riscv-riscv64.raw -m 2G -nonet
```
Credentials: `root`:`root`. Due to FreeBSD 14 regression, `if_re` driver crashes the guest kernel: https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=275920


## Screenshots

Arch RISC-V guest running Plasma 6 graphical session in RVVM:

![image](https://github.com/user-attachments/assets/f04cbbbb-db76-4940-b055-191a0e794741)

Haiku RISC-V guest (X512 fork, upstream almost works) in RVVM:

![image](https://github.com/user-attachments/assets/3a7d3f22-c363-4cdf-b62e-8dcd79a1d882)

Buildroot guest running DOOM Shareware in RVVM:

![image](https://github.com/user-attachments/assets/d1e1c61a-934b-4d7e-bb66-b2edcf69c860)

Photo of RVVM guest rendering graphics on a physical GPU with VFIO PCI passthrough:

![image](https://github.com/user-attachments/assets/8e324d9d-a60a-418f-9215-a8ef048de8b8)

RVVM running Haiku RISC-V guest on a Windows 98 host with working networking

![image](https://github.com/user-attachments/assets/fcd9d52f-612b-4b77-905e-6ceacf8df68a)

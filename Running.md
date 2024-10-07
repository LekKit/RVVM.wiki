## Running RVVM

[![Demo](https://img.shields.io/badge/Check%20it%20out-WASM%20Demo-red?style=for-the-badge)](https://lekkit.github.io/test/index.html)

CLI Example: Launches a dual-core VM with 2 GiB of RAM, 1280x720 display. Runs OpenSBI + U-Boot firmware, Arch RISC-V guest.
```
rvvm fw_payload.bin -i archriscv.img -m 2G -smp 2 -res 1280x720
```

Extended help:
```
Usage: rvvm [bootrom] [-m 256M] [-k kernel] [-i drive.img] ...

    [bootrom]        Initial M-mode firmware (OpenSBI, U-Boot, etc)
    -k, -kernel ...  Load S-mode kernel payload (Linux, U-Boot, etc)
    -i, -image  ...  Attach preferred storage image (Currently NVMe)
    -m, -mem 1G      Memory amount, default: 256M
    -s, -smp 4       Cores count, default: 1
    -rv32            Enable 32-bit RISC-V, 64-bit by default
    -cmdline    ...  Override default kernel command line
    -append     ...  Modify kernel command line
    -nvme       ...  Explicitly attach storage image as NVMe device
    -ata        ...  Explicitly attach storage image as ATA (IDE) device
    -serial     ...  Add more serial ports (Via pty/pipe path), or null
    -dtb        ...  Pass custom Device Tree Blob to the machine
    -dumpdtb    ...  Dump auto-generated DTB to file
    -jitcache 16M    Per-core JIT cache size
    -nojit           Disable RVJIT (For debug purposes)
    -nogui           Disable display GUI
    -nonet           Disable networking
    -v, -verbose     Enable verbose logging
    -h, -help        Show this help message
```

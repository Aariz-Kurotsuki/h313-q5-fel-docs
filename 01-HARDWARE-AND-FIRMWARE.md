# HARDWARE AND FIRMWARE

Everything below was read from the box over FEL, from the stock firmware image, or
from the files in `~/h313-linux/`. Where a statement is an inference, it is
marked **(inferred)** or **(unverified)**.

---

## 1. The two boxes

### 1.1 T96mini H313 (the box on the bench)

| Property | Value | How it was read |
|---|---|---|
| Marketing name | T96mini / X96Q-class TV box | board string `T96mini_H313_V1.1` |
| SoC | Allwinner **H313** (H616 family) | FEL `soc=00001823(H616)` |
| SoC ID | `0x00182300` | `sunxi-fel version` |
| DRAM | **DDR3** | vendor `fes1.fex` is the DDR3 payload; LPDDR4 payload does not work |
| FEL USB ID | `1f3a:efe8` | `lsusb` |
| FEL scratchpad top | `0x00027e00` | `sunxi-fel version` |
| Die-variant reg | `0x03000024 = 0x00003b00` | `sunxi-fel readl` |
| Secure/efuse word | `0x03006200 = 0x32c05d00` | `xfel read32` |
| Board DTB | `sun50i-h313-x96-q.dtb` | Armbian image `/boot` |
| eMMC | one `mmcblk0`, largest non-boot device | gadget-init scans `/sys/block` |
| Red LED | **PH6**, active-high | board DTB `leds/led-red = <&pio 7 6 0>` |
| PIO base | `0x0300B000` | led-stub.S |
| UART | `ttyS0` @ 115200 | Armbian bootargs |

The "H313" is a cost-reduced H616. `sunxi-fel` treats it as H616, and the two
RVBAR die variants matter (see 02 §7).

### 1.2 iATV Q5 Plus S905W2 (a *different* device)

Present only as a download:

```
~/Downloads/iATV_Q5_Plus_S905W2_v11.1.1.347_2510090326_img.zip   1.1 GiB
└── iATV Q5 Plus S905W2 v11.1.1.347 2510090326 img.img           1,925,890,552 bytes
```

This is an **Amlogic S905W2** image dated 2025-10-09. It is **not** the Allwinner
box and is not touched by any script here. Amlogic boxes use the **Amlogic USB
Burning Tool** (or `aml-flash`), not PhoenixSuit, and their boot chain is entirely
different (`BL2 → BL30 → BL31 → U-Boot`). Nothing in this document applies to it
except the general "flash stock first, keep a backup" rule.

Do not feed this `.img` to PhoenixSuit. It will not work.

---

## 2. Stock firmware on the H313 box

The box shipped with a **Boxput iATV Q5** Android TV build:

```
ik316_atvse_ATVBox_Q5_secure_v10.112.1.150_uart0_2301030153.img
1,629,398,016 bytes   (1.52 GiB)   build date 2023-01-03
```

Path as seen on the old Windows install:

```
C:\Users\Aariz Kurotsuki\Downloads\Boxput_iATV_Q5_v10.112.1.150_230103_10_LS\
  Boxput_iATV_Q5_v10.112.1.150_230103_10_LS\Firmware\<the .img above>
```

Notes:

- `secure` in the name means the image is AVB-signed and the vendor boot chain
  expects signatures.
- `ik316` is the board/OEM identifier, not the SoC name.
- `uart0` means UART0 is enabled in the firmware — useful if the UART pads exist.
- The image is an Allwinner **IMAGEWTY** container (see §4).

The modified image built from it is:

```
~/h313-linux/boxput_linux_gadget.img     1,629,598,720 bytes
```

It is 200,704 bytes larger than the stock image quoted above. That difference is
consistent with a replaced `boot`/`vbmeta`/UDISK section, but the exact section
map has not been decoded. **(unverified)**

---

## 3. Partition layout (from the stock firmware)

`sys_partition.fex` was found at offset **5156** inside the stock `.img`, and a
second copy of the layout (`super.fex`) at offset **83699**. The layout reported
by the firmware tooling was:

| # | Name | Size (sectors) | Purpose |
|---|---|---|---|
| 7 | `misc` | 32,768 | bootloader control block (BCB), recovery commands |
| 8 | `recovery` | 65,536 | recovery ramdisk/kernel |
| 9 | `cache` | 2,097,152 | OTA cache |
| 10 | `vbmeta` | 32,768 | **AVB0** verification metadata |
| 11 | `metadata` | 32,768 | encryption/metadata |
| 12 | `private` | 32,768 | vendor private data |
| 13 | `frp` | 1,024 | factory reset protection |
| 14 | `empty` | 31,744 | padding |
| 15 | `media_data` | — | media |
| 16 | `UDISK` | — | `/data`, the big user partition |

The exact byte offset of `UDISK` was never confirmed. Do not guess it when writing
a raw ext4 image; a wrong offset destroys `boot`/`super`/`vbmeta`.

`fstab.sun50iw9p1` is embedded at offset **48,252,237** inside the stock image and
confirms the same mount layout.

---

## 4. Image container formats seen

| Magic | Meaning | Files |
|---|---|---|
| `IMAGEWTY` | Allwinner PhoenixSuit full-firmware container | stock `.img`, `boxput_linux_gadget.img` |
| `sunxi-secure` | Allwinner **TOC1** secure-boot table | `vendor-toc1.fex` |
| `sunxi-package` | Allwinner boot package (contains `u-boot`) | `vendor-bootpkg.fex` |
| `eGON` / `eGON.BT0` / `eGON.FEL` | Allwinner boot0/SPL header | `fes1.fex`, `vendor-uboot.fex`, U-Boot SPL |
| `ANDROID!` | Android boot image (v0/v2) | `orig-boot.fex`, `custom-boot.img` |
| `AVB0` | Android Verified Boot vbmeta | `orig-vbmeta.fex`, `custom-vbmeta.fex` |
| `d00dfeed` | Flattened Device Tree (FDT) | `vendor-sunxi.fex` |

### 4.1 `vendor-toc1.fex` (1,490,944 bytes)

Starts with ASCII `sunxi-secure`. Its entry table lists, in order:

```
rootkey, monitor, monitor, optee, optee, u-boot, u-boot,
boot, vbmeta, recovery, dtbo, dtb, board-cfg
```

Each entry carries a hash/signature blob. This is the **secure-boot manifest** of
the stock firmware: the BootROM/loader checks these against the burned root key.
If you replace `u-boot` or `boot`, this table no longer matches unless you can
re-sign it with Boxput's private key (you cannot).

### 4.2 `vendor-uboot.fex` (1,032,192 bytes)

Starts with `8e 01 00 ea` — an ARM `b` instruction — followed by the ASCII string
`uboot` at offset 4, then version strings `4.0.0` / `2.0.0`, load addresses
`0x40000000` / `0x0fc00000`, and a `J` marker. This is the vendor **signed
U-Boot** extracted from the boot package. It is boot0-style (loads at
`0x40000000`), not a mainline `u-boot-sunxi-with-spl.bin`.

It is the thing PhoenixSuit uploads after `fes1.fex`. It already contains the
eMMC driver and can boot `boot.fex`.

### 4.3 `vendor-bootpkg.fex` (1,277,952 bytes)

Starts with ASCII `sunxi-package`, with an `MIE;u-boot` entry at offset 0x3c.
This is the container that wraps `vendor-uboot.fex` (and likely ATF/monitor/OP-TEE
blobs). It is the `boot_package.fex` equivalent.

### 4.4 `vendor-sunxi.fex` (129,024 bytes)

A valid FDT (`d00dfeed`), total size `0x1e7c5` (124,869) bytes. This is the
board/SoC device tree used by the vendor U-Boot (`sunxi.fex` / `board.dtb`). It is
**not** the Linux kernel DTB; the Linux DTB is `dtb.dtb`
(`sun50i-h313-x96-q.dtb`, 38,397 bytes).

### 4.5 `orig-vboot.fex` / `orig-vvbmeta.fex` (16 bytes each)

```
orig-vboot.fex    d3 8f fb 3e 00 ...   (16 bytes)
orig-vvbmeta.fex  1b 58 7e ff 00 ...   (16 bytes)
```

These are 16-byte stubs, not real partition images. They are almost certainly
placeholders/AVB footers captured while dumping. Do not flash them as partitions.

---

## 5. Android Verified Boot (AVB) on this box

The stock `vbmeta` is a 4,096-byte **AVB0** structure. The stock `boot` is a
32 MB Android boot image:

| Field | Stock `orig-boot.fex` | Custom `custom-boot.img` |
|---|---|---|
| Magic | `ANDROID!` | `ANDROID!` |
| Header version | 2 | 0 |
| Kernel size | 18,657,288 | 14,237,014 |
| Kernel compression | raw | **gzip** (`1f 8b 08 08`) |
| Kernel load | `0x40080000` | `0x40080000` |
| Ramdisk size | 758,560 | 258,943 |
| Ramdisk load | `0x43000000` | `0x43000000` |
| Tags | `0x40000100` | `0x40000100` |
| Page size | 2048 | 2048 |
| Cmdline | `androidboot.selinux=enforcing ... buildvariant=user` | `console=ttyS0,115200 console=tty0 loglevel=7 root=/dev/ram0 rw` |

The custom ramdisk is byte-for-byte the gadget initramfs
(`gadget-initrd.gz`, 258,943 bytes → 533,504 bytes cpio containing `/init`).
The custom kernel is `Image.gz` (14,237,014 bytes → 42,621,440 bytes raw
`Image`).

**Two AVB problems:**

1. Changing `boot` changes its hash. `vbmeta` contains a hash descriptor for
   `boot`, so a standard AVB check fails.
2. The stock `vbmeta` is signed with Boxput's key, which is not available. You
   cannot simply re-sign it.

The usual escape is a `vbmeta` with **flags = 3** (disable verity + disable
verification) or a chained/unsigned vbmeta. Whether `custom-vbmeta.fex` does that
is determined by its header (see `04-FILES.md` and the parse in `03` §5).

> **Do not assume** the custom image boots just because PhoenixSuit reports
> "Burn Success". Burn success only means the image was written, not that AVB or
> the kernel hand-off accepted it.

---

## 6. Boot chains

### 6.1 Stock cold boot

```
BROM
 └─ boot0 / TOC0 (signed, on eMMC)
     └─ U-Boot (vendor, signed, from boot package)
         └─ boot.img (Android, AVB-verified via vbmeta)
             └─ Android TV (Boxput iATV Q5)
```

### 6.2 FEL boot (what this project uses)

```
BROM in FEL mode (USB 1f3a:efe8)
 └─ fes1.fex  @ 0x28000  (AArch32, DDR3 init, returns to FEL)
     └─ sunxi-fel writes SPL header + BL31 + U-Boot + DTB + kernel + initrd
         └─ reset64 0x40000000  (AArch64 warm reset into BL31)
             └─ BL31 → U-Boot → booti(Image, initrd, dtb)
                 └─ gadget-init: eMMC exposed as USB mass storage
```

The second half is exactly what `fel-flash.sh` does. The weak link is
`reset64`: RVBAR is not accepting writes on this unit (02 §7).

### 6.3 The "modified firmware" path (alternative)

```
BROM → boot0 (signed) → vendor U-Boot (signed)
     └─ boot partition = custom-boot.img (Linux gadget kernel + initrd)
         └─ gadget-init: eMMC exposed as USB mass storage
```

This keeps the signed boot0/U-Boot and only replaces the `boot` partition. It
still has to get past AVB (see §5). If it works, it is the cleanest path: no
`reset64`, no RVBAR fight.

---

## 7. What the box can and cannot do without a TV

| Output | Available? | Consequence |
|---|---|---|
| HDMI | Only after a kernel/Android boots | No use while debugging FEL/BL31 |
| Red LED (PH6) | Yes, from bare metal | The only cheap "did my code run" signal |
| UART0 | Pads may exist but no cable was used | Would be the best debug channel |
| USB FEL | Yes | Control channel from host |
| Ethernet | Only after Linux boots | Not available during FEL |
| Fastboot | Enabled in the Armbian U-Boot build | Fallback if `booti` fails |

`CONFIG_FASTBOOT=y`, `CONFIG_CMD_FASTBOOT=y`,
`CONFIG_USB_FUNCTION_FASTBOOT=y`, `CONFIG_FASTBOOT_FLASH_MMC=y`,
`FASTBOOT_FLASH_MMC_DEV=1` are all set in the Armbian U-Boot. `ums`
(`CONFIG_CMD_UMS`) is **disabled**. That is why the project used a custom
initramfs instead of U-Boot's own mass-storage command.

---

## 8. Physical controls

- **FEL entry:** hold the white reset button, plug the USB-A cable into the host,
  release after ~2 s. The board can be powered from USB alone; the 5 V PSU is only
  needed if USB power is insufficient.
- **Power cycle:** unplug USB **and** PSU for ~5 s. This is required after a
  wedged FEL session.
- **Factory test (Android):** on the stock remote, press **Down ×11**, then
  **Right**. `FactoryBoxTest` opens. It calls `DeviceAuthUtil.checkAuth()`; a
  clone board without Boxput's activation key shows **"Invalid device"**.
- **Android recovery/settings password:** `888888` is used on these Boxput
  builds (seen in the chat), but this is model-specific **(unverified here)**.

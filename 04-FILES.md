# FILE INVENTORY (`~/h313-linux/`)

Generated 2026-11-30 from the files actually on disk. Sizes are bytes. Hashes are
SHA-256, truncated where shown (full values below the table for the critical
artefacts).

---

## 1. Executables and scripts

| File | Size | What it is | Notes |
|---|---:|---|---|
| `fel-flash.sh` | 9,223 | **Main runner**: fes1 DDR3 init + SPL header + BL31/U-Boot/kernel/DTB/initrd upload + `reset64` | Current version; see the `reset64 $BL31_ADDR` bug in 02 §7.4 |
| `fel-flash.sh.bak` | 9,209 | Backup of the previous runner | Keep for diff |
| `fel-boot-fes1.sh.deprecated` | 8,614 | Older hand-rolled fes1 flow | Superseded |
| `flash-emmc.sh` | 1,485 | Safe host-side `dd` to the gadget eMMC | Refuses non-USB and small targets |
| `extract-fit.sh` | 1,148 | Splits `u-boot-sunxi-with-spl.bin` → `uboot-proper.bin`, `bl31.bin`, `uboot-ctrl.dtb` | Uses `dumpimage` |
| `make-gadget-initrd.sh` | 960 | Compiles `gadget-init.c` and packs `gadget-initrd.gz` | Needs `aarch64-linux-gnu-gcc` |
| `make-led-stub.sh` | 336 | Assembles `led-stub.S` → `led-stub.bin` | Needs ARM64 binutils |
| `sunxi-fel-new` | 88,160 | Current `sunxi-fel` built from source, knows H616/H313 | Use this, not `/usr/bin/sunxi-fel` |
| `rvbar-stub.S` | 1,600 | AArch32 EL3 stub: un-gate CCU, write both RVBARs, request RMR | `clang --target=armv7a-none-eabi`; TARGET override via `-DTARGET=0x...` |
| `rvbar-stub.bin` | 100 | Built for `TARGET=0x4fd00000` (real payload / LED stub) | For full run |
| `rvbar-test.bin` | 96 | Built for `TARGET=0x30000` (SRAM LED test, no DRAM needed) | Used 2026-11-30 |

## 2. Boot payloads

| File | Size | Load address | Role |
|---|---:|---|---|
| `fes1.fex` | 41,952 | `0x28000` | Vendor AArch32 DDR3 init; returns to FEL |
| `.fel-spl-header.bin` | 64 | `0x20000` | Minimal sunxi SPL header (`eGON.FEL`, SPL v0.1) |
| `bl31.bin` | 49,265 | `0x40000000` | ARM Trusted Firmware BL31 |
| `uboot-proper.bin` | 727,176 | `0x4a000000` | U-Boot proper |
| `uboot-ctrl.dtb` | 28,400 | `0x4a0b1888` | U-Boot control DTB (immediately after U-Boot) |
| `Image` | 42,621,440 | `0x40080000` | Raw ARM64 Linux kernel |
| `Image.gz` | 14,237,014 | — | Gzip of `Image` (used inside `custom-boot.img`) |
| `dtb.dtb` | 38,397 | `0x4fa00000` | `sun50i-h313-x96-q.dtb` board DTB |
| `gadget-initrd.gz` | 258,943 | `0x4ff00000` | Static initramfs exposing eMMC over USB |
| `gadget-init` | 532,368 | — | The static `/init` binary inside the initramfs |
| `led-stub.bin` | 168 | `0x4fd00000` | AArch64 PH6 blink stub, then `br 0x40000000` |
| `fel-flash.env` | 243 | `0x4fc00000` | `#=uEnv` boot environment |
| `fel-flash.scr` | 200 | — | Old `.scr` form (not used by current script) |
| `fel-flash.cmd` | 128 | — | `booti` command text |
| `fel-boot.cmd` | 142 | — | Older boot command text |
| `fel-boot.scr` | 214 | — | Older script |
| `uInitrd` | 15,483,712 | — | Armbian initrd (not used by the gadget flow) |

## 3. OS image and full firmware

| File | Size | Role |
|---|---:|---|
| `armbian-x96q-ddr3.img` | 2,101,346,304 | Armbian Bookworm server for X96Q DDR3; the target OS |
| `boxput_linux_gadget.img` | 1,629,598,720 | Modified Allwinner full firmware (stock Q5 + Linux boot) |
| `custom-boot.img` | 33,554,432 | 32 MB Android boot: `Image.gz` + gadget initrd |
| `custom-vbmeta.fex` | 4,096 | AVB0, 1 byte different from stock (`rollback_index_location` 0→3) |
| `orig-boot.fex` | 33,554,432 | Stock Android boot (for diff/rollback) |
| `orig-vbmeta.fex` | 4,096 | Stock AVB0 |
| `orig-vboot.fex` | 16 | 16-byte stub (not a partition) |
| `orig-vvbmeta.fex` | 16 | 16-byte stub (not a partition) |

## 4. Vendor components extracted from the Q5 firmware

| File | Size | Magic | Role |
|---|---:|---|---|
| `vendor-toc1.fex` | 1,490,944 | `sunxi-secure` | Secure-boot TOC (rootkey, monitor, optee, u-boot, boot, vbmeta, recovery, dtbo, dtb, board-cfg) |
| `vendor-uboot.fex` | 1,032,192 | `8e 01 00 ea` + `uboot` | Vendor signed U-Boot (boot0-style) |
| `vendor-bootpkg.fex` | 1,277,952 | `sunxi-package` | Boot package container (`MIE;u-boot`) |
| `vendor-sunxi.fex` | 129,024 | `d00dfeed` | Vendor board/SoC FDT (`sunxi.fex`) |

## 5. Broken/obsolete — do not use

| File | Size | Why not |
|---|---:|---|
| `spl.bin` | 32,768 | Truncated SPL (only 32 KB of a 40 KB SPL) |
| `uboot.bin` | 1,015,808 | Starts 8 KiB **inside** the SPL; not U-Boot proper |
| `u-boot.itb` | 1,007,616 | Intermediate FIT; use `extract-fit.sh` outputs |
| `u-boot-sunxi-with-spl.bin` | 1,048,576 | Source image; not loaded directly by the script |
| `xfel.7z` | 537,488 | Not a 7z archive (download error); the `xfel/` source tree is the usable copy |

## 6. Tool trees

| Path | Size | Contents |
|---|---:|---|
| `phoenixsuit/` | 53 MB, 71 files | PhoenixSuit 1.10.2 (Windows) + drivers + DLLs |
| `xfel/` | 13 MB, 41 files | xfel source tree (H616 chip tables) |

## 7. Full hashes of critical files

```
26fcb62775039c73858371dac6979df8d473f0858bb9c9a43839117a303ee745  fes1.fex
7104905bc084f9eae60f15fb289f074045854f118145c412e8c1c3f6439b76b0  armbian-x96q-ddr3.img
5a90800bf406f5688468edf94ea00f61fa605ab4793234c3e2ba0fb8b8902546  Image
f4846cf74ab7c083af6a921daaf301b114280c0b1777443cee199de52a236ad2  Image.gz
90fe96958507d575fbbf10551c99a98e7a9e22a6c9409de5fbe42ec1a143bc7f  dtb.dtb
f890959eeb69f679a33afd788a79d58275cfe4cdd84c7d780159a2c0027c05f4  bl31.bin
7b22b17eb1fa4b606983fa816c1df78864424e1f355017e34adf17b4634147fb  uboot-proper.bin
8b00daebb8cb072aa00e6195c3aa64fa73816e9c682eb87bd25fad18264d7fbd  uboot-ctrl.dtb
f93e7d348339bbc1a520aaec807aa7815e7285153a03897cbaece4b4bd3ee8b5  fel-flash.sh
1370c44b041136e63adb20d57fc7e3a21bc60cb9ef4b5610929a15b7bd1ab257  gadget-init
f07f0ea518c79a15116fa3b1c7ac9f741193b090028c3765bab24be78d3aa043  gadget-initrd.gz
5f3506a6b763027ed7a331ec3741d18bb5ff951c5174495b9b93963f22870b78  led-stub.bin
a903054f927fb8343de814b073cd2a858f8eb1cfa24d829c28310ac5121e4757  custom-boot.img
178eb770084573d7bbfd0b578f8caf25852bffd2156b6d43dd2698a75b89a380  custom-vbmeta.fex
7783393c547ea3d66f9db5ed672168afee840d23811d5c7150b25c3e2285035c  orig-boot.fex
4c6503542a96bc91a17b6b92b953089e1359c2041c1521846b8b7fd22504d9c5  orig-vbmeta.fex
15b829a1378ae7890588e44d7c457464ca6f3392d58b4a21bef447fc097609a4  vendor-toc1.fex
f11b1a93c5885bea683d1575a4292440fd3ff5a449f5077e7c7284b9a050d9f6  vendor-uboot.fex
ce22604b542425b266cf69525520865ec5d159eb1a1d76b1f06a0af1867d7ab4  vendor-bootpkg.fex
0791c04ec1415e79bff1cc5173a85eb382b0e483a1293ef168c64bbf1b6347dd  vendor-sunxi.fex
9497f42f54ccd72828f1ad66284f0de6317e51a9c089f0c78c2fff06aff7c271  boxput_linux_gadget.img
```

Verify at any time with:

```bash
cd ~/h313-linux
sha256sum -c <<'EOF'
26fcb62775039c73858371dac6979df8d473f0858bb9c9a43839117a303ee745  fes1.fex
a903054f927fb8343de814b073cd2a858f8eb1cfa24d829c28310ac5121e4757  custom-boot.img
178eb770084573d7bbfd0b578f8caf25852bffd2156b6d43dd2698a75b89a380  custom-vbmeta.fex
9497f42f54ccd72828f1ad66284f0de6317e51a9c089f0c78c2fff06aff7c271  boxput_linux_gadget.img
EOF
```

## 8. Related files outside `~/h313-linux/`

| Path | Why it matters |
|---|---|
| `/dev/sdb` (14.6 GB Cruzer) | Currently holds `armbian-x96q-ddr3.img` (UUID `a52750ab-633c-42c6-a14d-04a0935768e0` = the image's root), **not** Ventoy. One 2 GB `armbi_root` partition. |
| `~/Downloads/iATV_Q5_Plus_S905W2_...zip` | Amlogic Q5 **Plus** image — different device |
| `~/Documents/copied.txt` | H313 session checkpoint (misnamed; not a copy log) |
| `~/Documents/From-Windows/` | Unrelated game/document copy; do not touch |
| `~/.bash_history` | ADB 3580 commands, AVB key extraction, `mount /mnt/win` |
| `/mnt/win` | Old Win11 `C:` mount (contains `Users/Aariz Kurotsuki`) |

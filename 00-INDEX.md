# Q5 / H313 TV-BOX PROJECT — DOCUMENTATION INDEX

Last updated: 2026-11-30
Author: reconstruction from the actual artefacts in `~/h313-linux/`, the OpenCode
session `H313 fes1.fex SRAM load address`, the Google Takeout *My Activity* export,
and the shell history. Nothing here is copied from a tutorial; every command and
address below was observed on this machine.

> **Read this first.** If you are another AI or a human taking over: `00` (this file)
> and `06-HANDOVER.md` are enough to continue. `02` and `03` are the two technical
> runbooks. `05` is the list of traps that already cost this project days.

---

## 1. What the project actually is

There are **two different boxes** in the files. Do not mix them up.

| Name in this project | SoC | Where it appears | Status |
|---|---|---|---|
| **T96mini H313** (the physical box) | Allwinner H313/H616, `0x1823` | FEL ID `1f3a:efe8`, `T96mini_H313_V1.1` | Being converted to Armbian |
| **Boxput iATV Q5** (the Android build on it) | same Allwinner chip | `ik316_atvse_ATVBox_Q5_secure_v10.112.1.150_...img`, 2023-01-03 | Stock Android the box shipped with |
| **iATV Q5 Plus S905W2** (a *different* box) | Amlogic S905W2 | `~/Downloads/iATV_Q5_Plus_S905W2_v11.1.1.347_...img.zip` | Untouched; needs Amlogic USB Burning Tool |

The phrase "Q5" in the chats almost always means **the Boxput iATV Q5 Android
firmware running on the T96mini H313 clone**, not the Amlogic Q5 Plus. The whole
`vendor-*.fex`, `custom-boot.img`, `custom-vbmeta.fex`, `boxput_linux_gadget.img`
set belongs to the Allwinner Q5 image.

## 2. The goal

Run Linux (Armbian) on the T96mini H313, headless, with the eMMC writable from the
host over USB — without a TV, without a serial console, and without bricking the
box.

The chosen strategy, in order:

1. **FEL boot** a small Linux kernel + initramfs that exposes the eMMC as a USB
   mass-storage gadget (the host sees `/dev/sdX`).
2. `dd` `armbian-x96q-ddr3.img` onto that `/dev/sdX`.
3. Power-cycle; Armbian boots from eMMC.

A second strategy was developed in parallel after step 1 stalled:

4. **PhoenixSuit** a modified full firmware (`boxput_linux_gadget.img`) whose
   `boot` partition is a Linux gadget kernel instead of Android. If it boots, the
   same `dd` step follows.

## 3. Current status (honest)

### Works / verified

- The box enters **FEL mode**: `lsusb` → `1f3a:efe8 Allwinner ... FEL/flashing mode`.
- `sunxi-fel` (current build, `./sunxi-fel-new`) sees it as
  `soc=00001823(H616)`, `scratchpad=00027e00`.
- Vendor `fes1.fex` loads at **0x28000**, initialises DDR3, returns to FEL.
  DRAM test passes: write `0xc0ffee01` to `0x40000000`, read back `0xc0ffee01`.
- The full 42.6 MB payload (BL31, U-Boot, control DTB, kernel, board DTB,
  initramfs, LED stub, uEnv) uploads at ~290 kB/s with 100 % progress.
- `armbian-x96q-ddr3.img` (2.1 GB) is complete and loop-mountable.
- `gadget-initrd.gz` is a working static initramfs: it mounts configfs and exposes
  the largest `mmcblk` as a USB mass-storage LUN.
- A full Allwinner firmware image was assembled: `boxput_linux_gadget.img`
  (1,629,598,720 bytes).

### Does not work yet

- **The AArch64 hand-off.** `reset64` does not reach BL31 / the LED stub. After
  `reset64`, the SoC either re-enters BootROM FEL or goes silent; no LED blink, no
  U-Boot, no fastboot, no USB disk.
- Writes to both candidate RVBAR registers read back `0x00000000`:
  - `0x09010040` (what `sunxi-fel` picks for die-variant 0)
  - `0x08100040` (the alternative)
  This is the strongest clue: **RVBAR is not writable from FEL on this unit**, so a
  plain `reset64` cannot work. See `02-FEL-BOOT.md` §7 for the EL3-stub plan.
- The custom Android boot image has not been proven to boot. It embeds a
  **gzip-compressed** kernel (`Image.gz`) inside an Android boot header; the stock
  loader may expect a raw `Image`. See `03-Q5-ANDROID-AND-FLASHING.md` §6.
- `boxput_linux_gadget.img` has not been flashed/verified.

### Board facts observed

| Item | Value |
|---|---|
| FEL USB ID | `1f3a:efe8` |
| SoC ID | `0x00182300` (`H313/H616/T507/T517/H618`) |
| `sunxi-fel` scratchpad | `0x00027e00` |
| Board name | `T96mini_H313_V1.1` |
| Die-variant register | `0x03000024 = 0x00003b00` → low byte `0x00` (variant 0) |
| Secure-boot eFuse read | `0x03006200 = 0x32c05d00` → low byte `0x00` (bit 0 = 0) |
| RVBAR candidates | `0x09010040`, `0x08100040`; both read `0x00000000` after write |
| DRAM | DDR3, initialised by vendor `fes1.fex` |
| eMMC | exposed by the gadget as the largest non-boot `mmcblk` |
| Red LED | PH6, active-high, `PIO 0x0300B000` bank H |
| UART | `ttyS0` 115200 (pads may not be populated) |
| Ethernet | works in Armbian; host side is `enp2s0` (alx) |
| Stock Android ADB | TCP port **3580**, not USB |

> The `0x32c05d00` read is often interpreted as "secure boot not blown". That
> interpretation is **not proven**. The same register is a SID/efuse status word
> with many bits; only bit 0 was discussed. Treat secure-boot state as unknown.

## 4. Where everything lives

```
~/h313-linux/                 the whole project (3.3 GB)
├── fel-flash.sh              main FEL runner (see 02)
├── FEL-BOOT.md               older hand-written flow (still accurate on fes1)
├── flash-emmc.sh             safe host-side dd to the gadget eMMC
├── gadget-init.c             static /init that exposes eMMC over USB
├── led-stub.S                AArch64 heartbeat stub (blinks PH6, jumps BL31)
├── extract-fit.sh            splits u-boot-sunxi-with-spl.bin into BL31/U-Boot/DTB
├── armbian-x96q-ddr3.img     2.1 GB Armbian Bookworm image (target OS)
├── boxput_linux_gadget.img   1.63 GB Allwinner firmware with Linux boot
├── custom-boot.img           32 MB Android boot image: Image.gz + gadget initrd
├── custom-vbmeta.fex         4 KB AVB0 header (modified)
├── orig-boot.fex             32 MB stock Android boot (for diff/rollback)
├── orig-vbmeta.fex           4 KB stock AVB0 header
├── vendor-*.fex              signed vendor components from the Q5 firmware
├── phoenixsuit/              PhoenixSuit 1.10.2 Windows flashing tool
├── xfel/                     xfel source tree
└── sunxi-fel-new             current sunxi-fel built from source
```

A file-by-file table with sizes and roles is in `04-FILES.md`.

## 5. Reading order

1. `01-HARDWARE-AND-FIRMWARE.md` — what the box is, partitions, AVB.
2. `02-FEL-BOOT.md` — the FEL path, addresses, exact commands, why it stalls.
3. `03-Q5-ANDROID-AND-FLASHING.md` — Android side, ADB, PhoenixSuit, custom boot.
4. `04-FILES.md` — inventory.
5. `05-TROUBLESHOOTING.md` — every trap, symptom → cause → fix.
6. `06-HANDOVER.md` — state, unknowns, next experiments, do-not-do list.
7. `07-FEL-ONLY-OPTIONS.md` — what is still possible with FEL alone after
   RVBAR/reset64/EL3-stub all failed (eMMC over FEL, vendor boot0, SD slot).

## 6. Safety rules (learned the hard way)

- **Never** write `fes1.fex` to `0x20000`. It overwrites the BootROM FEL stack
  (`0x20000..0x27fff`) and wedges USB until a full power cycle. Use `0x28000`.
- A wedged box needs **power removed for ~5 s**, then reset-button + USB. Re-plugging
  the cable alone does not clear it.
- `reset64` is not a toy: it can leave the box in a state where FEL is dead until
  power-cycled. Nothing permanent is written by it, but you lose the session.
- Flashing a full firmware **does** write eMMC. Back up the stock image first
  (`boxput_linux_gadget.img` is derived from it; keep a pristine copy).
- The stock Android is AVB-signed. Modifying `boot` without handling `vbmeta`
  will fail verification (see 03 §5).
- Do not use `~/h313-linux/uboot.bin` (it starts 8 KiB inside the SPL) or
  `spl.bin` (truncated 32 KB). Use `extract-fit.sh` outputs.
- Do not touch unrelated personal folders. This project only needs `~/h313-linux/`.

## 7. Sources used for this documentation

| Source | What was taken |
|---|---|
| `~/h313-linux/*` | All addresses, sizes, headers, code, observed outputs |
| OpenCode session `ses_dd7b7c0a6ffeLI8UV1qNLDHWVc` | Full FEL debugging narrative (228 msgs) |
| `~/Documents/copied.txt` | Session checkpoint (H313, not a copy log) |
| Google Takeout `takeout-20261130T074837Z` → `My Activity/AI Mode` | Q5 Android / factory-test / PhoenixSuit / RVBAR conversation |
| `~/.bash_history` | ADB-3580 commands, AVB public-key inspection, `mount /mnt/win` |
| `~/h313-linux/phoenixsuit/` | Tool version and bundled DLLs |

Freebuff/Freecode contain **nothing** about this project (Freebuff = desktop
shortcuts + Horizon; Freecode = stateless). Google Gemini Apps (Jan–May 2026) is
also unrelated (Bloom/HD3000 themes).

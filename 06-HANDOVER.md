# HANDOVER — state, unknowns, and what to do next

Last updated: 2026-11-30
Project: run Linux on the **T96mini H313** box that shipped with **Boxput iATV Q5**
Android. Not the Amlogic Q5 Plus.

---

## 1. One-paragraph summary

The box enters FEL, the vendor `fes1.fex` initialises DDR3, and a complete
42.6 MB Linux payload (BL31, U-Boot, kernel, DTB, gadget initramfs) uploads
correctly. The only thing that does not work is the **AArch64 hand-off**:
`reset64` cannot write RVBAR on this unit (both candidate registers read back 0),
so the SoC returns to BootROM/FEL instead of starting U-Boot. A parallel path was
built — a modified full firmware whose Android `boot` partition is a Linux gadget
— but its `vbmeta` is not a valid AVB bypass and its kernel is gzip-compressed, so
it is unlikely to boot as-is. The next step is to either (a) make RVBAR writable
(un-gate CPUX_CFG, or write it from an AArch32 EL3 stub), or (b) fix the modified
firmware's vbmeta/kernel and flash it.

---

## 2. Status table

| Item | State | Evidence |
|---|---|---|
| FEL entry | ✅ works | `lsusb` → `1f3a:efe8` |
| DDR3 init via `fes1.fex` | ✅ works | `0xc0ffee01` round-trip |
| Payload upload (42.6 MB) | ✅ works | 100 % progress, sizes verified |
| `reset64` → BL31 | ❌ fails | RVBAR reads 0; returns to FEL |
| LED stub | ⚠️ loaded but never entered | `fel-flash.sh:214` uses `$BL31_ADDR` |
| U-Boot / fastboot | ❌ never reached | no `18d1:4ee7`, no disk |
| Gadget initramfs | ✅ built | cpio contains `/init`, configfs code |
| Armbian image | ✅ complete | 2.1 GB, loop-mountable |
| USB stick | ⚠️ holds Armbian, not Ventoy | `sdb1` = `armbi_root` UUID match |
| Stock Android ADB | ✅ worked historically | TCP 3580 commands in history |
| Factory test | ⚠️ trap | "Invalid device", Home intercepted |
| Stock firmware backup | ⚠️ **verify you have a pristine copy** | `boxput_linux_gadget.img` is modified |
| `custom-boot.img` | ⚠️ unproven | gzip kernel, hdrver 0 |
| `custom-vbmeta.fex` | ❌ wrong for the job | flags=0, 1-byte change breaks signature |
| `boxput_linux_gadget.img` | ⚠️ unflashed/unverified | 1.63 GB IMAGEWTY |

---

## 3. The two viable paths (decision tree)

```
Do you want to keep the stock Android boot chain?
│
├─ YES → Path A: FEL boot (no eMMC writes until the gadget appears)
│        1. Make RVBAR writable, or use an AArch32 EL3 RMR stub.
│        2. Boot the gadget kernel → /dev/sdX.
│        3. dd Armbian to eMMC.
│        4. Power-cycle → Armbian.
│
└─ NO  → Path B: replace the boot partition (PhoenixSuit full firmware)
         1. Fix custom-boot.img: use raw Image (not Image.gz).
         2. Fix vbmeta: flags=2, or confirm the bootloader ignores vbmeta.
         3. Rebuild boxput_linux_gadget.img.
         4. PhoenixSuit burn → gadget kernel → /dev/sdX.
         5. dd Armbian to eMMC.
```

Path A is safer: it writes nothing to eMMC until you explicitly `dd`. Path B can
brick the boot chain if the burn is wrong; keep the stock image.

---

## 4. Next experiments, ranked

### A1. CCU un-gate → FAILED (done 2026-11-30)

```bash
sudo xfel write32 0x0300163c 0x00010001
sudo xfel write32 0x09010040 0x12345678 ; read32 -> 0x00000000
sudo xfel write32 0x08100040 0x12345678 ; read32 -> 0x00000000
```

RVBAR does not latch even with `CPUX_CFG` un-gated. The CCU theory is dead.

### A2. AArch32 EL3 stub — implemented, needs one console run

`~/h313-linux/rvbar-stub.S` is built and ready. It runs via `exe` at EL3, writes
both RVBARs itself, and issues RMR. The first host-side attempt returned without a
visible reset and left FEL unresponsive (`usb_bulk_send() ERROR -7`), which means
the stub executed and tore down the BROM USB stack. Whether the CPU reached the
target was not observable remotely.

Run it at a real terminal with the box freshly power-cycled, and **watch the red
LED**:

```bash
cd ~/h313-linux
sudo ./sunxi-fel-new write 0x30000 led-stub.bin
sudo ./sunxi-fel-new write 0x28000 rvbar-test.bin
sudo ./sunxi-fel-new exe 0x28000
```

- 6 blinks → RVBAR works; change `fel-flash.sh:214` to `"$FEL" reset64 "$LED_ADDR"`
  and run the full flow.
- Nothing → try `-DTARGET=0x40000000`, then the vendor-boot0 path (02 §7.5 C).

**Result (2026-11-30): FAILED — no blink, then `usb bulk send error`.** The stub
ran but never reached the AArch64 target. Likely `exe` is not at EL3 / RMR is
masked, so the MCR raises an undefined exception and the core hangs. RVBAR stays
0. The FEL-only route is exhausted; see 02 §7.5 for the three remaining paths
(serial console, vendor boot0, PhoenixSuit).

### A3. Chainload vendor U-Boot

`vendor-uboot.fex` is the signed vendor boot0-style U-Boot. If it can be loaded
and executed in AArch32, it has an eMMC driver and can boot `custom-boot.img`
without RVBAR. Open questions: entry contract, required monitor/OP-TEE blobs,
whether it expects the TOC. Research first; don't burn eMMC on a guess.

### B1. Fix and test the modified firmware

1. Rebuild `custom-boot.img` with raw `Image` (42,621,440 bytes), page 2048,
   load `0x40080000`, ramdisk `gadget-initrd.gz`, cmdline as in 03 §4.
2. Decide the vbmeta strategy. The current one is **not** a bypass (03 §5).
   - If the bootloader ignores vbmeta: flash and see.
   - If not: you need `flags=2` and an unlocked loader, or Boxput's key.
3. Rebuild `boxput_linux_gadget.img` (no build script exists; preserve the stock
   layout).
4. Burn with PhoenixSuit on Windows (VM or the old Win11).

### B2. Verify the stock image exists

Before any B-path burn, confirm you have the pristine
`ik316_atvse_ATVBox_Q5_secure_v10.112.1.150_uart0_2301030153.img`
(1,629,398,016 bytes). If only `boxput_linux_gadget.img` exists, you have **no
rollback**. Extract it again from `/dev/sda3` (`/mnt/win`) or re-download the
exact Boxput build.

---

## 5. Open questions

1. **Is RVBAR actually locked, or just clock-gated?** The CCU test (A1) answers
   this. Until then, all `reset64` work is guesswork.
2. **Is secure boot blown?** `0x03006200 = 0x32c05d00`, bit 0 = 0. That is not a
   complete answer; the SID word has many fields. Do not brick the box on the
   assumption that it is "unlocked".
3. **Does the stock loader decompress a gzip kernel?** Unknown. The original boot
   used raw. Test with a raw rebuild.
4. **Does the stock bootloader verify the vbmeta signature?** If yes, the 1-byte
   edit guarantees failure. If no, `flags=0` still makes it verify `boot`, so the
   custom boot hash fails anyway.
5. **Where exactly is `UDISK`?** Never confirmed. Do not write raw `/data`.
6. **What is the exact `boxput_linux_gadget.img` section map?** The four
   `IMAGEWTY`/three `AVB0` markers were not decoded.
7. **Was the ADB-3580 path fully persistent?** `persist.sys.usb.config` is; the
   `pm disable-user` state lasts until factory reset.

---

## 6. Do-not-do list

- **Do not** write `fes1.fex` to `0x20000`. Use `0x28000`.
- **Do not** run `reset64` repeatedly without a power cycle in between; each
  failed attempt can wedge the link.
- **Do not** flash `boxput_linux_gadget.img` without a pristine stock image and a
  recovery plan.
- **Do not** assume "Burn Success" means it boots.
- **Do not** write a raw ext4 to a guessed `UDISK` offset.
- **Do not** use `uboot.bin`, `spl.bin`, or `xfel.7z`.
- **Do not** touch `~/Documents/From-Windows/`; it is unrelated and root-owned.
- **Do not** mix the Amlogic Q5 Plus image with PhoenixSuit.

---

## 7. If you are an AI picking this up

1. Read `00-INDEX.md`, then `02-FEL-BOOT.md` §7, then this file.
2. Check the box's current state first:

   ```bash
   lsusb | grep 1f3a:efe8
   cd ~/h313-linux && sudo ./sunxi-fel-new version
   sudo ./sunxi-fel-new readl 0x03000024
   sudo ./sunxi-fel-new readl 0x03006200
   ```

3. Do not re-litigate the DDR3 init or the payload upload; both are proven.
   The only unknown is the AArch64 hand-off.
4. If you change `fel-flash.sh`, note that the LED stub is currently dead code
   (line 214). Fix that before drawing conclusions from "no blink".
5. All the evidence is in `01`–`05`. The hashes in `04` let you verify you are
   working on the same artefacts.

---

## 8. Where the old (wrong) documentation is

`~/Documents/migration-docs/` is about the **OpenCode/Brave Windows→Linux
migration**, not this project. It was written from a misread of the first request.
It is kept only because it documents the separate data-recovery work. **Do not use
it for the TV box.** The Q5/H313 documentation is this folder
(`~/Documents/tvbox-docs/`).

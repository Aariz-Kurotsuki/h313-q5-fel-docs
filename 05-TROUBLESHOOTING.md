# TROUBLESHOOTING — every trap this project hit

Ordered roughly by when you meet them. Each entry is **symptom → cause → fix**.
Commands are for a real terminal on the host (`artix@ATLAS`).

---

## 1. `usb bulk send error` after writing `fes1.fex`

**Symptom**

```
sudo xfel write 0x20000 fes1.fex
usb bulk send error
```

then every later `xfel`/`sunxi-fel` command fails, and `lsusb` may still show
`1f3a:efe8`.

**Cause** — `0x20000` is inside the BootROM FEL stack
(`scratchpad=0x00027e00`, so the stack occupies `0x20000..0x27fff`). Writing
41,952 bytes there overwrites the BROM's own USB code.

**Fix** — use the vendor header's run address, `0x28000`:

```bash
sudo sunxi-fel write 0x28000 fes1.fex
```

Then power-cycle before retrying (see §3).

---

## 2. FEL is enumerated but unusable

**Symptom**

```
libusb_claim_interface() ERROR -5: Entity not found
can't set config #1, error -71
device descriptor read/64, error -71
usb_bulk_send() ERROR -4: No such device
```

`lsusb` shows `1f3a:efe8`, but nothing works.

**Cause** — the BROM USB stack was torn down by a warm reset or a bad write. The
device node is stale; the USB link is wedged.

**Fix** — a real power cycle, not a re-plug:

1. Unplug USB **and** the 5 V PSU.
2. Wait 5 s.
3. Hold reset, plug USB, release after 2 s.
4. `lsusb | grep 1f3a:efe8`.

Re-plugging the cable alone does not clear it.

---

## 3. `sunxi-fel` from the distro fails on H616/H313

**Symptom**

```
sunxi-fel: Fatal: cannot find a USB device
# or an assertion / unknown SoC
```

**Cause** — `/usr/bin/sunxi-fel` v1.4.2 predates H616 (`0x1823`).

**Fix** — use the current build in the project:

```bash
cd ~/h313-linux
./sunxi-fel-new version
# AWUSBFEX ID=0x00182300(H313/H616/T507/T517/H618) ...
```

`fel-flash.sh` already defaults to `./sunxi-fel-new`.

---

## 4. `sunxi-fel` misparses commands after `exe`

**Symptom**

```
Invalid command ...
```

when a command follows `exe` in the same invocation, e.g.

```bash
sunxi-fel write 0x28000 fes1.fex exe 0x28000 write 0x40000000 ...
```

**Cause** — a known parser bug: the `exe` handler advances `argv` by 3 instead of
2, so the next token is skipped/misread.

**Fix** — run `exe` in its own invocation. DDR state persists across invocations
(only the USB handle is reopened):

```bash
sunxi-fel write 0x28000 fes1.fex exe 0x28000
# then a separate call for the next command
```

`fel-flash.sh` does this in `ddr_init()`.

---

## 5. `xfel` cannot initialise this DDR3

**Symptom** — `xfel` only offers an LPDDR4 payload for H616; the board is DDR3.

**Cause** — xfel's H616 DDR payload is LPDDR4-specific.

**Fix** — do not use xfel for DDR init. Use the vendor `fes1.fex` at `0x28000`
with `sunxi-fel`.

---

## 6. `reset64` does nothing / box stays in FEL

**Symptom**

```
==> requesting AArch64 warm reset into the heartbeat stub
==> Handed off. ...
$ lsusb
... 1f3a:efe8 ...
```

No LED blink, no U-Boot, no USB disk. The device number may increment
(104 → 106), meaning it re-entered FEL.

**Cause** — RVBAR does not accept the written entry point. Measured:

```
xfel write32 0x09010040 0x12345678 ; xfel read32 0x09010040  -> 0x00000000
xfel write32 0x08100040 0x12345678 ; xfel read32 0x08100040  -> 0x00000000
```

So RMR jumps to whatever RVBAR already holds (behaves like `0x00000000` →
BootROM → FEL).

**Fix / next steps**

1. `CPUX_CFG` un-gate was **tried and failed** (2026-11-30): both RVBARs still
   read `0x00000000`. Do not repeat it.
2. Use the AArch32 EL3 stub instead: `~/h313-linux/rvbar-stub.S` →
   `rvbar-test.bin`; see `02-FEL-BOOT.md` §7.5 B for the console procedure.
3. If the stub does not work, chainload the vendor signed U-Boot, or flash the
   modified firmware whose `boot` is a Linux gadget (03).
4. Or avoid `reset64` entirely: chainload the vendor signed U-Boot, or flash the
   modified firmware whose `boot` is a Linux gadget (03).

---

## 7. The red LED never blinks (and the script lies about it)

**Symptom** — you expect ~6 blinks at hand-off; nothing.

**Cause** — the current `fel-flash.sh` loads `led-stub.bin` at `0x4fd00000`, but
the final line is:

```bash
"$FEL" -v reset64 "$BL31_ADDR"      # not $LED_ADDR
```

The header comment and log still say "reset64 into the stub". The stub is dead
code.

**Fix** — either change line 214 to:

```bash
"$FEL" -v reset64 "$LED_ADDR"
```

or remove the stub and fix the comment/log. Do not use "no blink" as evidence
about the stub until this is fixed. (RVBAR is still the real blocker.)

---

## 8. `lsusb` shows the device but `sunxi-fel` times out

**Symptom** — `readl` returns `rc=124`, or `usb bulk send error`, while `lsusb`
still lists `1f3a:efe8`.

**Cause** — stale USB entry after the SoC left the BROM. The device is gone but
the host has not re-enumerated.

**Fix** — power-cycle (§2). If it persists, try another USB port (rear USB 2.0,
no hub) and a shorter cable.

---

## 9. `uboot.bin` / `spl.bin` do not boot

**Symptom** — loading `uboot.bin` at `0x4a000000` or `spl.bin` at `0x20000`
fails or hangs.

**Cause**

- `uboot.bin` (1,015,808 bytes) starts **8 KiB inside** the SPL
  (`combined[0x8000:]`), so it is not U-Boot proper.
- `spl.bin` is a truncated 32 KB copy (the real SPL is ~40 KB).

**Fix** — regenerate the real components:

```bash
cd ~/h313-linux
./extract-fit.sh
# uboot-proper.bin 727176 bytes
# bl31.bin          49265 bytes
# uboot-ctrl.dtb    28400 bytes
```

---

## 10. `grep` finds nothing in `h616.c`

**Symptom**

```
grep -n "0x|ccu|cpu|reset" ~/h313-linux/xfel/chips/h616.c
# no output
```

**Cause** — in basic regex, `|` is literal inside double quotes; the pattern is
one impossible string. Also, `h616.c` may only contain the chip table.

**Fix** — use `-E` and single quotes:

```bash
grep -nE '0x|ccu|cpu|reset' ~/h313-linux/xfel/chips/h616.c
grep -nE '1823|0901|0810'   ~/h313-linux/xfel/fel.c
```

Be aware that some of these registers live in `fel.c`/`soc_info.c`, not
`chips/h616.c`.

---

## 11. AI safety filter refuses a large `h616.c` paste

**Symptom** — the assistant answers "I can't help with that" right after a full
C file is attached.

**Cause** — low-level boot/efuse/unlock keywords in a large file trip a
false-positive filter.

**Fix** — paste only the relevant 10–15 lines:

```bash
grep -n -C 5 -E 'rvbar|reset|0x0901' ~/h313-linux/xfel/fel.c
```

and frame it as "standard Linux boot on my own box".

---

## 12. `xfel.7z` is not a 7z archive

**Symptom**

```
7z x xfel.7z
ERROR: Cannot open the file as [7z] archive
Is not archive
```

**Cause** — the download was truncated/HTML (537,488 bytes, no 7z magic).

**Fix** — the `xfel/` source tree is already extracted; or download the release
asset properly:

```bash
curl -L -o xfel.7z https://github.com/xboot/xfel/releases/download/v1.4.0/xfel-linux-x64-v1.4.0.7z
```

(Do not use `https://github.com` alone — that returns HTML.)

---

## 13. No HDMI signal

**Symptom** — box powered, HDMI connected, nothing.

**Cause** — nothing has booted yet. `console=tty0` only produces output once a
kernel runs. In FEL there is no display output.

**Fix** — use USB (`lsusb`, `lsblk`, LED) as the debug channel. Only connect HDMI
when testing a boot path that reaches a kernel/Android. The 5 V PSU is required
for HDMI output; USB power alone may not be enough.

---

## 14. Android factory test: "Invalid device", Home does nothing

**Symptom** — `FactoryBoxTest` opens (Down ×11, Right), shows "Invalid device",
and Home is intercepted.

**Cause** — `DeviceAuthUtil.checkAuth()` fails because the clone board lacks
Boxput's factory activation key.

**Fix** — reboot. To prevent it, disable the factory app over ADB (§15):

```bash
adb shell su -c "pm disable-user --user 0 com.android.facAppManager/.MainReceiver"
```

---

## 15. `adb connect` fails

**Symptom** — `adb devices` shows `offline`/`unauthorized`, or no device.

**Cause** — wrong port, unauthorised key, or a stale adb server.

**Fix**

```bash
# the box uses TCP 3580, not 5555
adb kill-server
adb start-server
adb connect <BOX_IP>:3580
adb devices

# if unauthorized, use the key the box already trusts:
sudo mount -t ntfs3 -o ro /dev/sda3 /mnt/win
cp "/mnt/win/Users/Aariz Kurotsuki/.android/adbkey"* ~/.android/
chmod 600 ~/.android/adbkey
adb kill-server && adb start-server
adb connect <BOX_IP>:3580
```

Find the box:

```bash
SUBNET=$(ip -4 route | awk '/proto kernel/ {print $1; exit}')
nmap -p 3580 --open -n "$SUBNET"
```

If ADB is locked out entirely, see 03 §1.4 (raw `/data` ext4 route) — but confirm
the `UDISK` offset first.

---

## 16. `pm disable-user` / `setprop` do not stick

**Cause** — `pm disable-user` survives until factory reset; `setprop` without
`persist.` does **not** survive reboot.

**Fix** — use the persistent property and verify:

```bash
adb shell getprop persist.sys.usb.config
adb shell su -c "setprop persist.sys.usb.config adb"
adb reboot
adb shell getprop persist.sys.usb.config
```

---

## 17. PhoenixSuit "Burn Failed"

**Cause** — one of:

- image for the wrong SoC (Amlogic Q5 Plus image on the Allwinner box),
- modified image with an invalid TOC/signature (`vendor-toc1.fex` no longer
  matches),
- USB driver/port/cable problem,
- box in a half-wedged FEL state.

**Fix**

1. Confirm the image is for `ik316`/Allwinner, not S905W2.
2. Full power cycle, rear USB 2.0 port, short cable.
3. Reinstall the Allwinner driver (`phoenixsuit/InstallUSBDrv.bat`).
4. Try the **stock** image first. If stock burns and modified does not, the
   problem is the modification (AVB/TOC), not the tool.
5. Check `vendor-toc1.fex`/`vbmeta` before burning (03 §5).

**"Burn Success" is not boot success.** It only means the bytes were written.

---

## 18. Modified boot does not boot (AVB)

**Symptom** — burn succeeds, but the box falls back to recovery/Android, or
bootloops, or shows a verification error.

**Cause** — `custom-vbmeta.fex` has `flags = 0` (verification **enabled**) and
differs from stock by one byte (`rollback_index_location` 0→3), which also
invalidates the vbmeta signature. The custom `boot` hash no longer matches.

**Fix** — pick one:

- Do not modify `boot`; use the FEL/gadget path (02).
- Use a vbmeta with `flags = 2` **and** an unlocked bootloader that does not
  verify the vbmeta signature (not guaranteed).
- Obtain Boxput's signing key (not available).

See 03 §5 for the byte-level evidence.

---

## 19. Custom boot hangs silently (gzip kernel)

**Symptom** — no HDMI, no USB gadget; the box may sit forever.

**Cause** — `custom-boot.img` puts `Image.gz` (gzip) in the kernel field. The
stock loader may expect a raw `Image` (the original was raw, 18.6 MB).

**Fix** — rebuild `custom-boot.img` with the raw `Image` (42,621,440 bytes), or
confirm the loader decompresses gzip. See 03 §4.1.

---

## 20. Writing the wrong `UDISK` offset destroys the firmware

**Cause** — `UDISK` (`/data`, `mmcblk0p16`) has no confirmed byte offset in this
project. A guessed offset can overwrite `boot`, `super`, or `vbmeta`.

**Fix** — never guess. Derive the offset from `sys_partition.fex` **and**
`sunxi_mbr.fex`/`sunxi_gpt.fex` (the eMMC logical start is typically 36,864
sectors / `0x1200000`, but verify on this image). Work on a copy first.

---

## 21. The USB stick is not Ventoy

**Symptom** — you expect a Ventoy exFAT partition and an ISO; `lsblk` shows:

```
sdb  14.6G
└─sdb1  2G ext4  armbi_root
```

**Cause** — the stick currently holds `armbian-x96q-ddr3.img` (its root UUID
`a52750ab-633c-42c6-a14d-04a0935768e0` matches the image). The earlier Ventoy
install was overwritten when the Armbian image was written.

**Fix** — decide which you want:

- Armbian boot stick: leave it.
- Ventoy + Windows ISO: re-run the Ventoy install (destroys the Armbian stick).

Do not assume "plugged in" means "the right stick".

---

## 22. `du`/`ls` permission denied on `~/Documents/From-Windows`

Unrelated to this project. That tree is owned by real root and the agent runs in a
user namespace. Do not touch it. See the separate migration notes.

---

## 23. Quick health checks

```bash
# Is the box in FEL?
lsusb | grep -E '1f3a:efe8|18d1:4ee7|1d6b:0104'

# Does FEL respond?
cd ~/h313-linux
sudo ./sunxi-fel-new version
sudo ./sunxi-fel-new readl 0x03000024     # die-variant register
sudo ./sunxi-fel-new readl 0x03006200     # efuse/SID word

# Is DDR3 up? (writes to DRAM, harmless)
sudo ./sunxi-fel-new writel 0x40000000 0xc0ffee01
sudo ./sunxi-fel-new readl  0x40000000    # expect 0xc0ffee01

# Is a gadget/fastboot device present?
lsblk -o NAME,SIZE,TRAN,MODEL
dmesg | tail -30

# Verify the project artefacts
cd ~/h313-linux && sha256sum -c <(sed -n '/^```$/,/^```$/p' ../Documents/tvbox-docs/04-FILES.md) 2>/dev/null || true
```

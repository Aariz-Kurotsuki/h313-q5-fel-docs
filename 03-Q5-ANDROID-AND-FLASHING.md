# Q5 ANDROID SIDE, AVB, PHOENIXSUIT, AND THE CUSTOM FIRMWARE

This file covers the "other half" of the project: the Boxput **iATV Q5** Android
build that shipped on the H313 box, how it was accessed, and the modified
firmware that was assembled to replace Android's boot with a Linux gadget.

It does **not** cover the Amlogic Q5 Plus (different SoC, different tools).

---

## 1. Stock Android: what it is and how it behaves

| Property | Value |
|---|---|
| Build | Boxput **iATV Q5**, `ik316_atvse_ATVBox_Q5_secure` |
| Version | `v10.112.1.150`, build `2301030153` (2023-01-03) |
| Android | TV build, `buildvariant=user`, SELinux enforcing |
| Boot | AVB-signed (`boot`, `super`, `vbmeta`) |
| ADB | **TCP port 3580**, not the usual 5555 |
| Factory app | `com.android.facAppManager` (`FactoryBoxTest`) |
| Remote app | `com.qstar.bleremoteguide` |
| OTA/settings password | `888888` (Boxput convention; unverified on this unit) |

### 1.1 Factory test mode

On the stock remote:

```
Down ×11, then Right
```

opens `FactoryBoxTest`. It calls `DeviceAuthUtil.checkAuth()`. On a clone board
without Boxput's factory activation key it shows **"Invalid device"**. Once the
factory test is running, the Home key is intercepted until reboot. The on-screen
keyboard/emoji picker can appear over it if the remote is spammed.

This mode is a trap: it is easy to enter by accident while frustrated, and it
makes the box look broken. Reboot to leave it.

### 1.2 ADB over Ethernet (the useful part)

The stock build exposes ADB on **TCP 3580** once ADB is enabled. The working
sequence (from `~/.bash_history`) was:

```bash
# find the box on the LAN
SUBNET=$(ip -4 route | awk '/proto kernel/ {print $1; exit}')
BOX_IP=$(nmap -p 3580 --open -n "$SUBNET" -oG - | awk '/3580\/open/{print $2; exit}')
echo "Found box at: $BOX_IP"

adb connect "$BOX_IP:3580"
adb devices
```

If the host key is not authorised, copy the Android ADB key from the old Windows
profile (the box had already authorised it):

```bash
sudo mkdir -p /mnt/win
sudo mount -t ntfs3 -o ro /dev/sda3 /mnt/win
cp "/mnt/win/Users/Aariz Kurotsuki/.android/adbkey"* ~/.android/
chmod 600 ~/.android/adbkey
adb kill-server && adb start-server
adb connect 192.168.0.102:3580
```

### 1.3 What was disabled

Once ADB was authorised:

```bash
adb shell su -c "pm disable-user --user 0 com.android.facAppManager/.MainReceiver"
adb shell su -c "pm disable-user --user 0 com.qstar.bleremoteguide/.BootReceiver"
adb shell su -c "setprop persist.sys.usb.config adb"
adb reboot
```

Goal: stop the factory-test app and the BLE remote guide from hijacking boot, and
make USB ADB available. Whether all three took effect on every boot is not
recorded; `persist.sys.usb.config` is persistent, the `pm disable-user` state
survives until a factory reset.

### 1.4 The `/data/misc/adb/adb_keys` plan

If ADB is **not** authorised and the box will not accept the host key, the
alternative is to write the authorised key directly into `/data`:

```
/data/misc/adb/adb_keys   (uid 1000, gid 2000, mode 0640,
                           SELinux u:object_r:adb_keys_file:s0)
```

`/data` is the `UDISK` partition (`mmcblk0p16`). The plan was to build a minimal
ext4 image containing only that file and write it to the `UDISK` offset over FEL
with `xfel`, touching no AVB-signed partition. This requires the exact `UDISK`
byte offset, which was **never confirmed**. Do not attempt it without confirming
the offset from `sys_partition.fex` + `sunxi_mbr.fex`/`sunxi_gpt.fex` first.

A safer variant: `adb push` the key once ADB works, or use `adb shell` to append
it. Use the raw-ext4 route only if ADB is completely locked out.

---

## 2. PhoenixSuit (the Windows flashing tool)

`~/h313-linux/phoenixsuit/` is a complete **PhoenixSuit 1.10.2** install
(`LocalVersion=1102`, `product=1600`), including:

```
PhoenixSuit.exe        main GUI
PhoenixDaemon.exe      background USB/FEL service
PhoenixInstall.exe     driver installer
DPInst.exe / DPInst64.exe
Drivers/               Allwinner USB driver
Phoenix_Fes.dll        FES/FEL protocol
Phoenix_Elf.dll        ELF payload handling
eFex.dll, luaeFex.dll  .fex image handling
LiveSuit.*             older LiveSuit compatibility
adb.exe, AdbWinApi.dll
```

Notes:

- It is a **Windows** tool. On Linux it needs a Windows VM or Wine; Wine +
  USB passthrough is unreliable. The reliable Linux equivalent for the FEL part
  is `sunxi-fel` (this project), but `sunxi-fel` cannot flash a full
  `IMAGEWTY` image the way PhoenixSuit does.
- PhoenixSuit uploads `fes1.fex` (AArch32) and then the signed vendor U-Boot.
  That is exactly why the vendor path works where mainline `reset64` does not:
  PhoenixSuit never uses `reset64`; it runs AArch32 code via `exe`.
- "Burn Success" means the image was written. It does **not** mean AVB accepted
  it or that the kernel booted.

### 2.1 Burn procedure (stock or modified image)

1. Install the Allwinner USB driver (`InstallUSBDrv.bat` or `DPInst64.exe`).
2. Open `PhoenixSuit.exe`.
3. Select the `.img`.
4. Put the box in FEL mode (reset + USB; PSU optional).
5. Start the burn; wait for 100 %.
6. Power-cycle and watch HDMI/LED.

If the burn fails at "Burn Failed":

- Wrong image for the SoC (Amlogic Q5 Plus image on an Allwinner box, or vice
  versa).
- Image modified without a valid signature/TOC.
- USB cable/port/driver issue; try a rear USB 2.0 port and a short cable.
- Box left in a half-wedged FEL state; full power cycle and retry.

The exact failure seen in this project was not captured verbatim, so no single
cause can be asserted. The image-integrity and AVB points below are the likely
ones.

---

## 3. Stock firmware anatomy

The stock image is an Allwinner **IMAGEWTY** container. Useful offsets found by
scanning:

| Offset | Content |
|---|---|
| `0x0000` | `IMAGEWTY` header |
| `5156` (`0x1424`) | `sys_partition.fex` (partition table) |
| `83699` (`0x14713`) | `super.fex` (second copy of layout) |
| `48,252,237` | `fstab.sun50iw9p1` |
| varies | `AVB0` vbmeta blobs, `ANDROID!` boot/recovery, `eGON` boot0 |

The partition layout is in `01-HARDWARE-AND-FIRMWARE.md` §3.

### 3.1 Extracting the AVB public key

The vbmeta public key identifies the signing key. The project computed its
SHA-1 to compare stock vs modified images:

```python
import struct, hashlib
d = open("vbmeta.fex","rb").read()
assert d[:4] == b"AVB0"
auth, aux = struct.unpack(">QQ", d[12:28])
# header: algorithm at 28, then 10 u64 offsets, then rollback/flags/loc, release[48]
(hoff,hsz,soff,ssz,pkoff,pksz,pmoff,pmsz,doff,dsz) = struct.unpack(">10Q", d[32:112])
base = 256 + auth
pk = d[base+pkoff : base+pkoff+pksz]
print("pk len", pksz, "sha1", hashlib.sha1(pk).hexdigest())
```

For this firmware:

```
AVB public key length : 1032 bytes
AVB public key SHA-1  : 2597c218aae470a130f61162feaae70afd97f011
AVB public key SHA-256: 7728e30f50bfa5cea165f473175a0880...
```

The private key is Boxput's and is not available. You cannot re-sign `boot` or
`vbmeta` for AVB.

---

## 4. `custom-boot.img` — the Linux gadget boot image

`custom-boot.img` is a 32 MB Android boot image, built from the stock
`orig-boot.fex` by replacing kernel + ramdisk + cmdline.

| Field | `orig-boot.fex` | `custom-boot.img` |
|---|---|---|
| Magic | `ANDROID!` | `ANDROID!` |
| Header version | 2 | 0 |
| Kernel size | 18,657,288 | 14,237,014 |
| Kernel load | `0x40080000` | `0x40080000` |
| Kernel format | raw ARM64 `Image` | **gzip** (`Image.gz`) |
| Ramdisk size | 758,560 | 258,943 |
| Ramdisk load | `0x43000000` | `0x43000000` |
| Ramdisk format | Android ramdisk | **gadget-initrd.gz** |
| Tags | `0x40000100` | `0x40000100` |
| Page size | 2048 | 2048 |
| Cmdline | `androidboot.selinux=enforcing ... buildvariant=user` | `console=ttyS0,115200 console=tty0 loglevel=7 root=/dev/ram0 rw` |

Verified contents:

- Kernel bytes are gzip: `1f 8b 08 08 ...`, decompress to 42,621,440 bytes
  (`Image`), first bytes `4d 5a 40 fa 19 98 74 14` (ARM64 Image header).
- Ramdisk bytes are byte-identical in size to `gadget-initrd.gz` (258,943),
  decompress to a newc cpio (533,504 bytes) containing:
  ```
  .  dev  proc  sys  tmp  config  init (532,368 bytes)  TRAILER!!!
  ```
- `init` is the static `gadget-init` binary that exposes the eMMC as USB mass
  storage.

### 4.1 The gzip-kernel risk

Android boot images normally carry a **raw** kernel. The stock loader may:

- pass the kernel to `booti`/`bootm`, which can decompress gzip, or
- copy it to `0x40080000` and jump, expecting raw `Image`.

If it does the latter, the box will jump into gzip data and die silently. The
original image was raw; the custom one is gzip. This is a **prime suspect** for
"burn succeeded but nothing boots". To eliminate it, rebuild with the raw
`Image` (42,621,440 bytes) instead of `Image.gz`, or use the kernel's
self-decompressing `Image.gz` only if the loader is known to handle it.

### 4.2 Rebuilding the boot image

There is no `mkbootimg` script in `~/h313-linux/`; the image was assembled
manually. If you rebuild, keep:

- page size 2048
- kernel load `0x40080000`
- ramdisk load `0x43000000`
- tags `0x40000100`
- cmdline as above
- header version 0 (or 2 if you need the v2 fields)

Then pad to 32 MB to match the partition size.

---

## 5. `custom-vbmeta.fex` — and why it is probably wrong

The stock `vbmeta` is a 4,096-byte AVB0 structure. The modified one is the same
size and differs by **exactly one byte**:

```
offset 0x7b : 0x00 -> 0x03
```

Offset `0x7b` is the **low byte of `rollback_index_location`** (field at 0x78).
Everything else is identical:

| Field | Stock | Custom |
|---|---|---|
| magic | `AVB0` | `AVB0` |
| version | 1.0 | 1.0 |
| auth block | 576 | 576 |
| aux block | 3200 | 3200 |
| algorithm | 2 (SHA-256 + RSA-2048) | 2 |
| **flags** | **0** | **0** |
| rollback_index | 0 | 0 |
| rollback_index_location | **0** | **3** |
| public key len | 1032 | 1032 |
| public key SHA-1 | `2597c218...f011` | same |

Two consequences:

1. **Verification is still enabled.** `flags = 0` means AVB verifies `boot`
   against the hash descriptor in `vbmeta`. The custom `boot` no longer matches,
   so a standard AVB check fails.
2. **The vbmeta signature is now invalid.** The header is part of the signed
   data; changing `rollback_index_location` without re-signing breaks the
   signature. (The private key is not available.)

So `custom-vbmeta.fex` does **not** disable verification and does **not**
re-sign anything. It looks like an attempted "move the rollback slot" tweak, not
a working AVB bypass.

If the goal is to boot a modified `boot` on an unlocked bootloader, the usual
approach is:

```bash
# Not possible here without the private key:
avbtool make_vbmeta_image --flags 2 --key boxput.pem ...
```

Alternatives that do not need the key:

- A bootloader that is already unlocked / ignores vbmeta (some Boxput builds
  are; verify `ro.boot.verifiedbootstate` and `ro.boot.flashing`).
- Flash only a modified `boot` **and** a `vbmeta` with `flags = 2`
  (`AVB_VBMETA_IMAGE_FLAGS_HASHTREE_DISABLED` + verification disabled), accepting
  that the vbmeta signature is invalid — this only works if the bootloader does
  not verify the vbmeta signature itself.
- Keep the stock `boot` and use the FEL/gadget path instead (02), which never
  touches AVB.

**Do not assume** `boxput_linux_gadget.img` will boot. Its vbmeta is the broken
one above unless it was rebuilt after this analysis.

---

## 6. `boxput_linux_gadget.img` — the modified full firmware

```
~/h313-linux/boxput_linux_gadget.img     1,629,598,720 bytes
sha256 9497f42f54ccd72828f1ad66284f0de6317e51a9c089f0c78c2fff06aff7c271
```

Facts from scanning:

- Starts with `IMAGEWTY` (Allwinner full-firmware container).
- Four `IMAGEWTY` markers in the first 3.5 MB
  (`0x0`, `0xc9784`, `0x210384`, `0x354784`).
- `AVB0` at `0xe7edd`, `0x22eadd`, `0x372edd` — three vbmeta copies/sections.
- `ANDROID!` at `0xd35f1`, `0x21a1f1`, `0x35e5f1`, `0xc57800`.
- `sunxi-secure` / `sunxi-package` markers around `0xe96xx` and `0x2302xx`.
- The string `gadget` appears around `0x2f08cdd` (~49.4 MB in), consistent with
  the gadget initramfs being embedded.

Interpretation **(inferred, not decoded)**: it is the stock Q5 firmware with the
`boot` partition replaced by `custom-boot.img` and `vbmeta` replaced by
`custom-vbmeta.fex`. The multiple `IMAGEWTY`/`AVB0`/`ANDROID!` hits are the
redundant A/B or multi-section copies inside the Allwinner container.

Because it is 1.63 GB, treat it as a **flashable image**, not something to `dd`
to a random block device. It is meant for PhoenixSuit (or a carefully verified
`xfel`/`sunxi-fel` sequence).

### 6.1 Before flashing it

1. Keep the pristine stock image. If you do not have the original
   `ik316_atvse_ATVBox_Q5_secure_v10.112.1.150...img`, extract it again from the
   old Windows disk or re-download the exact Boxput build. **Without it there is
   no rollback.**
2. Confirm the vbmeta problem (§5). If `flags = 0`, this image is very likely to
   fail AVB.
3. Confirm the kernel format (§4.1). If the loader needs raw `Image`, rebuild.
4. Check the image's TOC/signature with the vendor tooling before burning.
5. Have the FEL recovery path ready (02 §8).

---

## 7. What is proven vs. assumed

| Claim | Status |
|---|---|
| Box is Allwinner H313/H616, DDR3, FEL `1f3a:efe8` | **verified** |
| Stock Android is Boxput iATV Q5 secure, 2023-01-03 | **verified from firmware name/contents** |
| ADB over TCP 3580 works | **verified from shell history + chats** |
| Factory test opens with Down×11, Right | **observed** |
| "Invalid device" = missing Boxput activation key | **inferred**, consistent with clones |
| Stock boot is 32 MB Android, raw kernel | **verified by header parse** |
| Custom boot embeds Image.gz + gadget initrd | **verified by parse** |
| Custom vbmeta differs only in rollback_index_location 0→3 | **verified by byte diff** |
| Custom vbmeta therefore fails AVB | **inferred** from flags=0 + signature rules |
| `boxput_linux_gadget.img` contains the custom boot | **inferred** from markers, not decoded |
| Flashing it works | **not tested** |

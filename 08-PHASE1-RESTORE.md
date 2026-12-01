# PHASE 1 — RESTORE CONSUMER ANDROID TV FIRST

Status: 2026-11-30. **Nothing has been flashed yet.** This file records the
tooling and image verification done before the first write.

---

## 1. Tooling (verified present, no install needed)

**OpenixCLI** — open-source PhoenixSuit/OpenixSuit equivalent, already built:

```
/home/artix/tvbox/OpenixCLI/target/release/openixcli    v0.2.4 (aeee88d)
```

It implements FEL **and** FES (U-Boot) modes, `full_erase` flashing, per-partition
selection, `inspect`, `unpack`, `convert`, and a `raw` dd-style mode.

```bash
openixcli inspect <img>        # offline, works right now
openixcli flash <img> -m full_erase -a reboot
```

**Hawk Flasher / aw-tool** — also available (Rust repo reachable, cargo 1.99
installed) but not needed: OpenixCLI is already built and does the same FEL→FES
bootstrap.

**PhoenixSuit** — present at `~/h313-linux/phoenixsuit/` (Windows only, 1.10.2).

---

## 2. Image verification — `iATV Q5 H313 v10.112.1.936 2412211009.img`

```
/home/artix/tvbox/iATV Q5 H313 v10.112.1.936 2412211009.img/iATV Q5 H313 v10.112.1.936 2412211009.img
```

| Property | Value |
|---|---|
| Size | 1,635,025,920 bytes (1.52 GiB) |
| Magic | `IMAGEWTY` |
| Header version | `0x00000300` |
| Encrypted | **false** |
| Embedded files | 40 |
| MBR partitions | 17 (`bootloader`, `env`, `boot`, `super`, `misc`, `recovery`, `cache`, `vbmeta`, `vbmeta_system`, `vbmeta_vendor`, `metadata`, `private`, `frp`, `empty`, `media_data`, `Reserve0`, `UDISK`) |

### 2.1 `fes1.fex` — confirmed

| Check | Result |
|---|---|
| Offset in image | 2,969,600 |
| Size | **41,952 bytes** (`0xa3e0`) |
| Inner length field (`+0x10`) | `0xa3e0` = 41,952 ✔ |
| Magic | branch `be 04 00 ea` + `eGON.BT0` |
| SHA-256 | `26fcb62775039c73858371dac6979df8d473f0858bb9c9a43839117a303ee745` |
| Matches `~/h313-linux/fes1.fex` | **byte-identical** ✔ |
| Proven on this board | yes — DDR3 init + `0xc0ffee01` round-trip |

So the DDR/LPDDR3 primer that already worked on this box is exactly the one in
this consumer image.

### 2.2 Secure boot chain present

| File | Size | Magic | Meaning |
|---|---:|---|---|
| `toc0.fex` | 98,304 | `TOC0.GLH` | Allwinner TOC0 secure-boot table |
| `toc1.fex` | 1,490,944 | `sunxi-secure` | TOC1 (U-Boot/boot/vbmeta manifest) |
| `boot0_sdcard.fex` | 65,536 | — | signed boot0 for SD/eMMC |
| `u-boot.fex` | 1,032,192 | — | signed vendor U-Boot |
| `boot_package.fex` | 1,277,952 | `sunxi-package` | boot package |

The image carries a **signed** boot0/boot1, which is what `secure_type=1` needs.

### 2.3 Android boot image (`boot.fex`)

| Field | Value |
|---|---|
| Magic | `ANDROID!` |
| Kernel | 18,800,648 bytes, **raw** at `0x40080000` (not gzip) |
| Ramdisk | 758,538 bytes at `0x43000000` |
| Page size | 2048 |
| `vbmeta` flags | 0 (verification on), rollback 0 |

This is a normal consumer Android boot image — unlike our earlier
`custom-boot.img` (gzip kernel + broken vbmeta).

### 2.4 Partition map (from embedded `sys_partition.fex`)

`bootloader 65536 · env 32768 · boot 65536 · super 3407872 · misc 32768 ·
recovery 65536 · cache 2097152 · vbmeta/vbmeta_system/vbmeta_vendor 32768 each ·
metadata/private 32768 · frp 1024 · empty 31744 · media_data 32768 ·
Reserve0 32768 · UDISK rest`

---

## 3. What flashing it will do

`openixcli flash <img> -m full_erase -a reboot`:

1. puts the box in FEL → uploads the image's **own** `fes1.fex` (41,952 B) and
   signed `u-boot.fex` → enters FES (EFEX),
2. erases and writes the 17 partitions, BOOT0, BOOT1,
3. reboots.

The signed TOC0/TOC1 chain is written by the same image, so BROM verification is
satisfied. **This is the path that bypasses the RVBAR/AArch64 problem entirely.**

### Risks / rollback

- Full erase destroys whatever is currently on eMMC.
- Rollback = re-flash this same image (it is the recovery).
- If HDMI stays black after flashing, that is the known DTB-mismatch case; the
  fallback is Q1/Q3 H313 image + this image's `fes1.fex` spliced in
  (`openixcli unpack`, replace `fes1.fex`, repack / use `awimg`-style replace).

---

## 4. State at time of writing

- Box is in **FEL** (`lsusb` → `1f3a:efe8`, device 015).
- No write has been performed.
- Next action is the single `openixcli flash` command above, **on user approval**.

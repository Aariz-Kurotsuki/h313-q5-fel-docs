# WHAT YOU CAN STILL DO FROM FEL MODE

Status: 2026-11-30. Written after A1 (CCU un-gate) and A2 (AArch32 EL3 RMR stub)
both failed. RVBAR is not writable from the FEL bus and `exe` does not appear to
run at EL3. **Stop trying to leave FEL via RMR/reset64.**

What FEL actually gives you:

| Capability | Command | Notes |
|---|---|---|
| Read/write any physical address | `sunxi-fel read/write/readl/writel` | Includes DRAM after fes1 |
| Execute AArch32 code | `sunxi-fel exe <addr>` | Runs in whatever EL the BROM uses; no return contract beyond `mov pc,lr` |
| Read memory back to host | `sunxi-fel read <addr> <len> file` | ~290 kB/s, fine for MBs |
| DDR3 init | `write 0x28000 fes1.fex; exe 0x28000` | Proven |
| Write eMMC | **only via code you run with `exe`** | FEL itself has no storage access |

The last row is the key one. Every useful remaining option is "run AArch32 code
that does the storage work", not "make the CPU boot Linux".

---

## Option 0 — check for an SD slot (30 seconds, do this first)

H616 BROM boot order is SD0 → eMMC → SPI → USB(FEL). If this T96mini has a
microSD slot, an Armbian image on SD boots with **no FEL, no RVBAR, no reset64**.
The box is only stuck because it must boot from eMMC.

Look at the PCB / case. If there is a slot: write `armbian-x96q-ddr3.img` to a
card and try. This beats everything below.

---

## Option 1 — back up the eMMC over FEL (do this before any write)

You have no verified pristine stock image. An AArch32 MMC-read stub can dump the
whole eMMC into DRAM in chunks, and `sunxi-fel read` pulls each chunk to the host.
That gives a byte-exact rollback file.

Skeleton (must be completed against the H616 MMC0 registers):

```asm
@ AArch32: init MMC0, read LBA from r0 into buffer at r1, count in r2
@ MMC0 base 0x04020000 (verify), CCU gate in 0x03001000 range
```

Reference implementation to port: U-Boot `drivers/mmc/sunxi_mmc.c` +
`arch/arm/mach-sunxi/` (the arm32 build, not arm64). This is real work
(1–2 days) but it is the only way to get a backup without a working OS.

Effort: high. Value: high (rollback).

---

## Option 2 — bare-metal AArch32 eMMC writer (the deterministic win)

This is the strongest FEL-only path and it does **not** require any boot chain:

1. `fes1.fex` → DDR3 up.
2. Stream `armbian-x96q-ddr3.img` to DRAM in 8–16 MB chunks.
3. Each chunk: `exe` an AArch32 routine that writes those sectors to eMMC
   starting at the running LBA.
4. Verify by reading back and comparing (same routine, read path).
5. Power-cycle. The BROM then loads Armbian's own AArch64 SPL from eMMC sector
   16 and boots normally — **booting from eMMC never needs RVBAR or RMR.**

Why this works when everything else failed: the AArch64/RMR problem only exists
when returning from a FEL-loaded payload to the BROM. A cold boot from eMMC
starts in the BROM → SPL → BL31 → U-Boot → Linux chain with no return.

Requirements:
- An AArch32 MMC write routine for H616 (same source as Option 1, plus the
  write path and CID/CSD setup).
- A host loop: `write chunk → exe writer → read back → compare → next`.
- ~2.1 GB at ~290 kB/s = **~2 hours** of FEL upload. Run it overnight.

Risks: a bug in the writer corrupts eMMC. Mitigate with Option 1's backup and by
writing only after the read path is proven.

Effort: high, but bounded and testable.

---

## Option 3 — chainload the vendor boot0 (cheap to try, 5 minutes)

`vendor-uboot.fex` is AArch32, signed, and already contains an eMMC driver. If it
runs, it may expose **fastboot** or **UMS**, and then flashing is a normal host
operation.

```bash
cd ~/h313-linux
# fresh power cycle, box in FEL
sudo ./sunxi-fel-new write 0x28000 fes1.fex
sudo ./sunxi-fel-new exe 0x28000                 # DDR up
sudo ./sunxi-fel-new write 0x40000000 vendor-uboot.fex
sudo ./sunxi-fel-new exe 0x40000000              # entry point per its header
```

Then on the host:

```bash
lsusb                       # look for a fastboot/UMS device
fastboot devices
```

Unknowns: whether `vendor-uboot.fex` is the first or second boot0 stage, what
state it expects (stack, DRAM descriptors, TOC), and whether it needs
`vendor-bootpkg.fex` loaded first. If it hangs, nothing is written and a power
cycle recovers it.

Effort: minutes to try, unknown to finish.

---

## Option 4 — AArch32 Linux (armhf)

`exe` runs AArch32 natively, so an **armhf** kernel avoids AArch64 entirely:
load zImage + DTB + initramfs in DRAM, `exe` a trampoline that sets
`r0=0, r1=machid, r2=dtb`, jump.

Blocker: upstream Linux has **no 32-bit H616/H313 support** (no arm32 DTs, and
several drivers are arm64-only). You would be porting. Not recommended.

---

## Option 5 — watchdog reset instead of RMR

Writing the H616 watchdog (`0x03009000` range) and letting it reset the SoC gives
a real cold-ish reset. It does **not** jump to an RVBAR target, so it cannot start
your payload — but it *can* boot whatever is already in eMMC. Only useful after
Option 2 succeeds, as a cleaner alternative to unplugging.

---

## What to do, in order

1. **Check for an SD slot.** If yes, you are done.
2. **Option 1** — build the AArch32 MMC read stub and back up eMMC.
3. **Option 2** — same code + write path; flash Armbian in chunks; verify.
4. Option 3 in parallel if you want a faster win, but assume it will not work
   first try.

Do **not** spend more time on: `reset64`, RVBAR writes, CCU un-gating, or EL3
RMR stubs. All four are measured failures on this unit.

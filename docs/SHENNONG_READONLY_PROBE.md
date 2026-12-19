# Shennong read-only diagnostic probe (not yet booted)

This branch is derived from `port/shennong-ios27-base`. It is intended only for
an early diagnostic `fastboot boot` that must not write the phone's storage.
It is not a dual-boot, iOS-root, or daily-use candidate.

## Argument changes

Compared with the inherited houji boot arguments:

- `sheng-data-persist=2` became `sheng-data-persist=0`.
- `sheng-log=1` became `sheng-log=0`.
- `houji-logfs=1` became `houji-logfs=0`; `houji-logfs-period=1` became `0`.

The UFS read/diagnostic flags `native-source-storage=1`, `native-ufs-root=1`
and `native-ufs-diagnostics=1` remain. They must be checked against the final
`payload.json`; no boot is allowed until that check passes.

## Static write-path audit

The observations below are against the checked-in `drivers/ShengUfs` and
`package` sources:

- `drivers/ShengUfs/NativeUfs.cpp:1234-1305`: the persistent Data store window
  is "the only part of this driver that ever writes"; parsing rejects missing
  or out-of-range `sheng-data-persist`, giving mode 0. Only mode 2 opens the
  host write window; mode 1 is read-only.
- `NativeUfs.cpp:1475-1515`: logfs/misc write windows refuse opening unless
  `houji-logfs=1`; the parser defaults to 0.
- `NativeUfs.cpp:1592-1623`: the `sheng-log` region refuses opening unless
  `sheng-log=1`; the parser defaults to 0. Its write helpers also require the
  region to be open.
- `package/BootLog.c:2001` re-checks `houji-logfs` equals 1 before logfs/misc
  writes; `BootLog.c:2230` returns unless `sheng-log` equals 1.

This is a static argument-gating audit, not proof that no other driver or
later userspace stage writes. In particular, launchd setup preferences are
normally written to a mounted iOS Data volume. With the existing Android
`userdata` there is no valid `SHNGROOT` iOS root, so that launchd stage should
not be reached; a real boot trace is still required to confirm that.

## Remaining gates before any temporary boot

1. Build this branch on the private macOS runner and verify that produced
   `payload.json` kernel arguments contain the three zero-valued switches and
   no write-enabling duplicates.
2. Produce a boot image with a UEFI/BootShim known to load this UniXNU payload;
   the current private build produces only `payload.img`, not an Android boot
   image.
3. Reconfirm phone identity, `unlocked=yes`, `current-slot=b`, battery and a
   physical power-button recovery plan. Use official platform-tools. Do not
   run any `flash`, `erase`, slot switch, `format`, resize, or lock command.
4. Only after those gates, ask the user before the RAM-only `fastboot boot`.
   After the diagnostic result, return to Android and verify
   `sys.boot_completed=1` and `/data` is mounted.

No temporary boot has been performed with this branch.

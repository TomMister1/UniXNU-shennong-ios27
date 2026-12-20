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

## Built artifact verification (run 50555327598)

Private macOS build run 50555327598 completed `success` for this branch with
`steps=kernel payload`. The downloaded artifact was verified locally:

- `payload/payload.img`: 117,440,512 bytes, SHA-256
  `e44e0b65144bfc453f589c0e225f4de52414762776921e005412d3226adb6d00`.
- `kernel/kernel.macho`: 93,962,240 bytes, SHA-256
  `862a109e22848b484b78dd7834efa3cccdd5b959ba75cda190ef12b8f1b167bc`.
- Parsed `payload.json` has exactly one occurrence of each switch:
  `sheng-log=0`, `houji-logfs=0`, `houji-logfs-period=0`,
  `sheng-data-persist=0`. It has no positive-value duplicate. UFS read flags
  remain `native-source-storage=1`, `native-ufs-root=1`,
  `native-ufs-diagnostics=1`.
- `hardware_tested=false`; `kernel.json` still reports 3 missing closure
  references / 12 stubbed targets, `loadable=false`, `runtime_qualified=false`.

Artifacts are stored only under the session workspace
`work/artifacts/shennong-probe-run50555327598/` and the private GitHub
repository. This artifact is a read-only **diagnostic probe candidate**, not an
iOS system or a data-preserving dual-boot payload. No boot image has been
created for it and it has not been booted.

### Boot-image compatibility check

The public houji m2v/iOS16 boot-image package was checked as a possible loader
donor (public release asset `images.zip` for run 48939982225). It uses a
different package contract from this iOS27 probe:

- its payload FAT volume label is `HOUJIXNU`, while this UniXNU payload is
  `HOUJIPAY`;
- its payload contains `EFI/BOOT/BOOTAA64.EFI`, `Payloads/DarwinBoot.efi` and
  an iOS16 `unixnu.toml`; this probe payload contains none of the first two
  and uses the iOS27 boot configuration;
- the public iOS16 payload embeds an older kernel and GPU addon and is not the
  same boot contract as the iOS27 branch built here.

The iOS27 working branch's boot images were built with a locally maintained
UEFI image that is not in the public device repository. No matching public
iOS27 UEFI/build was found in the inspected sources, so no boot.img was
assembled and no third-party prebuilt firmware was run on the phone. A
matching UEFI source/build or the owner's reviewable UEFI artifact is still
required before any temporary boot.

The inherited board comments also fix the expected placement:
`board.toml:85-88` says the firmware scans `0xA8000000..0xB8000000` for the
FAT boot sector via `UniXNURamDiskDxe` (an owner patch), and
`board.toml:246-260` sets `ramdisk_offset=0x28000000` on `base=0x80000000`,
so the payload is expected at `0xA8000000`. The public iOS16 boot.img has a
different Android v0 header (`ramdisk_addr=0x01000000`, `page_size=2048`), a
`HOUJIXNU` FAT payload and separately loaded EFI files. Repacking our payload
with that header would not satisfy this board's expected loader path.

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

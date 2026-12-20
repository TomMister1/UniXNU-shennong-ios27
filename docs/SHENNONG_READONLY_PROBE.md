# Shennong read-only diagnostic probe

This branch is derived from `port/shennong-ios27-base`. It is intended only for
an early diagnostic `fastboot boot` that must not write the phone's storage.
It was tested twice via RAM-only `fastboot boot` on 2026-12-20; it is not a
dual-boot, iOS-root, or daily-use candidate.

## Argument changes

Compared with the inherited houji boot arguments:

- `sheng-data-persist=2` became `sheng-data-persist=0`.
- `sheng-log=1` became `sheng-log=0`.
- `houji-logfs=1` became `houji-logfs=0`; `houji-logfs-period=1` became `0`.

The UFS read/diagnostic flags `native-source-storage=1`, `native-ufs-root=1`
and `native-ufs-diagnostics=1` remain. The final built `payload.json` was
checked against these values before the test.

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
iOS system or a data-preserving dual-boot payload. A probe boot image was
later assembled from it and tested once via `fastboot boot`, as recorded below.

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

The iOS27 working branch's original boot images used a locally maintained
UEFI image that is not in the public device repository. Instead, the public
Kizashi3/uefi-houji source was adapted on fork branch `port/shennong-probe`
(payload label `HOUJIPAY`, size `0x07000000`, CRC32 `0x879cc6ca`), compiled
on a private macOS runner, and packed with a shennong DTB and the probe
payload. The built UEFI FD SHA-256 is
`9e41e11fc46a3103119b83e753f37f0d638c88f33f447132273ec64ee3398a89`.
No third-party prebuilt boot image was run on the phone.

The inherited board comments also fix the expected placement:
`board.toml:85-88` says the firmware scans `0xA8000000..0xB8000000` for the
FAT boot sector via `UniXNURamDiskDxe` (an owner patch), and
`board.toml:246-260` sets `ramdisk_offset=0x28000000` on `base=0x80000000`,
so the payload is expected at `0xA8000000`. The public iOS16 boot.img has a
different Android v0 header (`ramdisk_addr=0x01000000`, `page_size=2048`), a
`HOUJIXNU` FAT payload and separately loaded EFI files. Repacking our payload
with that header would not satisfy this board's expected loader path.

## Actual RAM-only boot observation (2026-12-20)

After the user explicitly confirmed one `fastboot boot` attempt, the assembled
probe image was tested without flashing:

- Pre-check: ADB attestation `shennong` / `23116PN5BC`, Android
  `sys.boot_completed=1`, slot `_b`, `ro.boot.flash.locked=0`, battery 100%.
- File: `boot-shennong-readonly-probe.img`, 119,476,224 bytes, SHA-256
  `a8be8902df884f411118978ad3c42ae2a5795ee53e0ee3891cd2a1e5406e5a06`.
  Android v0 header: page 4096, `ramdisk_addr=0xA8000000`; ramdisk SHA-256
  equals probe payload `e44e0b65...6d00`, RAM CRC32 `879cc6ca`.
- Official platform-tools fastboot output: `Sending 'boot.img' (116676 KB)
  OKAY`, `Booting OKAY`, exit success for the boot command.
- The user visually reported a screen resembling the UniXNU/UEFI menu/text,
  then the phone automatically returned to normal Android. No Apple logo,
  XNU console, iOS lock screen or iOS UI was observed. This is evidence of
  UEFI menu display only, not XNU handoff or iOS userland.
- After return: official ADB shows `sys.boot_completed=1`, attestation
  identity still shennong, slot `_b`, `/data` mounted with about 606 GiB
  available. No `flash`, `erase`, slot switch, resize or format was issued.
  Because the probe has `sheng-log=0`, `houji-logfs=0` and
  `sheng-data-persist=0`, no persistent kernel log was collected.

The cause of the automatic return is not yet determined. The inherited UEFI
build remains houji-oriented, and the kernel still contains the unresolved
stub set; this result must not be reported as a bootable or usable iOS.

## Further gates before further temporary boots

### Timeout-wait variant and second RAM-only attempt

After a first run showed the menu and auto-returned to Android, a second
payload copy was made by changing only the FAT file content
`EFI/UniXNU/unixnu.toml`: `timeout = 3` -> `timeout=-1 ` (same byte length,
still valid TOML). Its SHA-256 is
`e6d53a10b38883d60e0313cafd8fce93ec1662df60439b9797ad2656367a7484`
and its CRC32 is `0xc3fc7988`. The UEFI fork branch
`port/shennong-probe-wait` (commit `19c324c`) binds that CRC; a new UEFI build
(run 50560599687) and boot.img assembly (run 50561035823) succeeded.
The boot image is 119,476,224 bytes, SHA-256
`0a65d43bb6f95c886f37676717fb8732c66ecb707a0390c8951d82c23ff377c8`.

After explicit user consent to the second temporary boot, `fastboot boot`
again returned OKAY for the transfer and boot commands. The user reported:
the boot text/menu was visually misaligned and unreadable, they could not
make a selection, and the phone then automatically booted back to Android.
No Apple logo, XNU console or iOS UI was readable. The write switches were
still zero; no logfs/store was enabled.

After return, ADB again confirmed `sys.boot_completed=1`, attestation
shennong, slot `_b`, unlocked, `/data` mounted with about 606 GiB available.
No flash/erase/resize occurred. This observation points to a shennong vs
houji UEFI display/input mismatch, and it did not establish why the default
XNU handoff returns to Android. The UEFI must be adapted for shennong
framebuffer/input (and its memory/power board code reviewed) before further
meaningful interactive diagnostics.

### Display-adapted candidate and third RAM-only boot

The public UEFI fork branch `port/shennong-probe-display` (commit `1790025`)
changes the inherited houji geometry to the Android-reported shennong
resolution: SimpleFb PCD and PaintDxe bounds become 1440x3200, the early
foreground marker is moved to that stride, the unused framebuffer pixel-count
constant follows, and SMBIOS model strings identify Xiaomi 14 Pro /
23116PN5BC / shennong. Framebuffer base/length, panel/DSI setup, button input,
memory, PMIC and GPU power are still inherited from houji and not validated.

Private macOS run 50561696654 built the display-adapted firmware (`SILICIUM_UEFI.fd`
3,145,728 bytes, SHA-256
`7de196856cc1359a85650c2a679cdf6a113d48a563a4e9d2dbad1ceaa7114504`).
Run 50562101460 packed it with the timeout-wait payload and shennong DTB into
`boot-shennong-readonly-probe-wait.img` (119,476,224 bytes, SHA-256
`c4cdee9f5fc8f686c0452a54f27d7cd7a8d544620ab30a9c24b35e997c28e8d1`).
After explicit user consent, a third RAM-only `fastboot boot` loaded this
image: the transfer and Booting returned OKAY and no flash/erase/resize/slot
switch was issued. The user reported that the text was now aligned and
readable, but no selectable menu entries appeared; instead English error text
was shown and the phone automatically rebooted to Android. The user could not
read the exact error wording and did not see an Apple logo or XNU/iOS UI.
After return, ADB again confirmed `sys.boot_completed=1`, shennong
attestation, slot `_b`, unlocked, `/data` mounted with about 605 GiB
available. `/sys/fs/pstore` is permission-denied, so no persistent error log
was retrieved.

This confirms the 1440x3200 geometry change fixed the text layout, but the
public UEFI's UniXNU/DarwinBoot path still errors before presenting usable
entries. Next gates:

1. Build an error-pause diagnostic variant (no persistent writes) that keeps
   the UEFI error text on screen long enough for the user to photograph/copy;
   or update the public UEFI's UniXNU/DarwinBoot components to the iOS27
   profile's expected contract after auditing their source.
2. Ask the user again before any new RAM-only `fastboot boot`, reconfirm
   identity/unlocked/slot/battery/recovery, and never flash/erase/resize/switch
   slots during these probes.
3. Button input, memory, PMIC/GPU power, framebuffer base/length and panel/DSI
   still need shennong-specific evidence; do not treat the houji UEFI as a
   complete shennong port.

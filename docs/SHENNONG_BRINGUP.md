# Shennong source adaptation status

Date: 2026-12-20

## Status

Source-only work in progress. This branch has **not** been built, prelinked,
packaged, booted, or written to a phone. It must not be flashed. All hardware
results and `porting.toml` areas inherited from this branch's base describe
`houji`, not `shennong`.

## Host-side checks completed on 2026-12-20

- `unixnu defconfig shennong_ios27_defconfig -D <repo> --out <dir>` exits 0
  on Windows using the sibling text-only UniXNU checkout, resolving the
  iPhone17,2 profile, component graph and five patch series.
- `unixnu status --json` exits 0 and resolves the branch as `shennong`.
- `unixnu release --dry-run --check` fetches the pinned public feeds and
  writes `unixnu.lock`, then stops at the first macOS-only dependency:
  `compression_tool not found on PATH`. No kernel compile or prelink occurred.
- `unixnu.lock` is force-added because the upstream template's `.gitignore`
  otherwise hides the resolved public source pins.

These are L0/L1 host checks only. Windows is not a supported build host for the
kernel step; the absence of `compression_tool` is the first environmental
blocker, not a shennong hardware result.

## First macOS build (2026-12-20, run 50525706913)

The user's authenticated GitHub account was used to push this branch to the
fork `TomMister1/UniXNU-shennong-ios27` and to trigger the `macOS build`
workflow in the licensed mirror `TomMister1/UniXNU-shennong-build`. The run
used `macos-26`, Xcode 26.6, `shennong_ios27_defconfig`, the iPhone17,2
profile, and `steps=kernel`.

The workflow completed `success` and reports the built candidate
`kernel.macho` SHA-256
`0f1b62e528ef210aa2bad8e30ac31ecc3649e11782f2c6e0076780a154305a7c`.
However the profile passes `--allow-missing`, and `prelink.log` records
**3 unresolved closure references and 12 stubbed functions** with
`runtime qualification: pending`. The workflow publishes text logs rather
than the candidate image. This is therefore an L3 link/prelink milestone,
not a qualified kernel or a flashable candidate.

The raw run logs and the log artifact were downloaded under
`work/logs/run-50525706913-*` in the session workspace.

### Diagnostic run (run 50527731510)

The build mirror workflow was extended (in the separate build repository) to
print the prelink report, then run again with the same device inputs. It also
completed `success`, and reported candidate SHA-256
`34c6685b7b4b5e4cb01cc0904c8f731c2cbf4d9bd0c1c45e9935549672f506eb`
(93,962,240 bytes), `allow_missing=true`, `loadable=false`,
`runtime_qualified=false`, `native_link_address=0xfffffff007004000`,
`collection_slide=0x0`.

Exact unresolved closure references:

| Owner | Target | Sites |
| --- | --- | ---: |
| `com.apple.driver.AppleARMWatchdogTimer` | `0xfffffff007044478` | 1 |
| `com.apple.iokit.IOHIDFamily` | `0xfffffff00b72fce8` | 1 |
| `com.apple.security.sandbox` | `0xfffffff00b739538` | 1 |

Exact stubbed targets (12):

| Owner | Targets |
| --- | --- |
| `com.apple.driver.AppleARMPlatform` | `0xfffffff00ad3d814`, `0xfffffff00b2ab224` |
| `com.apple.driver.ApplePMGR` | `0xfffffff00abff7fc`, `0xfffffff00abffae8` |
| `com.apple.filesystems.apfs` | `0xfffffff00add41bc` |
| `com.apple.iokit.IOCryptoAcceleratorFamily` | `0xfffffff00ad449d0` |
| `com.apple.iokit.IOGPUFamily` | `0xfffffff00ac26044`, `0xfffffff00aca1d30` |
| `com.apple.security.Image4` | `0xfffffff00b11beac`, `0xfffffff00b11bf24`, `0xfffffff00b11bf90`, `0xfffffff00b11bfb0` |

The four Image4 targets are the same shennong-fork prelink gaps; they are
now reached through the iPhone17,2 profile and recorded as stubs rather than a
hard link failure. They must not be confused with a working security service.
The build stops at an L3 candidate artifact; neither run produced an image
eligible for `fastboot boot` on a data-bearing phone.

### Baseline comparison

The successful pre-GPU-era houji reference at `hannana-26/UniXNU` run
47511961900 (2026-12-05, `kernel.macho` SHA-256 `03cbf79e...`) provides an
earlier build reference. The later houji r101 log artifact from run
49523625958 is still available and its `prelink.log` also reports **3
unresolved closure references and 12 stubbed functions** (94,044,160-byte
candidate). Thus the same count on shennong is not a new shennong-specific
regression against that baseline, but it still is not an `allow_missing=false`
qualified result. The shennong log differs in statistics (for example 17,151
vs 17,137 resolved functions) and must be judged on its own evidence.

### Private payload build (run 50529746025)

The build mirror was made private and its workflow was changed to upload a
short-lived, owner-only payload artifact instead of requiring an encryption
secret. With `steps=kernel payload` and the repository's `seed/data.dbr`
copied to the runner, run 50529746025 completed `success` on 2026-12-20.

Local hashes of the downloaded artifact after extraction:

- `kernel/kernel.macho`: 93,962,240 bytes, SHA-256
  `96072d12bbd467008b54441ef3c1309882a75bd8425dd0a4b140a8bae79a2f08`.
  Its `kernel.json` has the same 3 missing / 12 stubbed targets and
  `loadable=false`, `runtime_qualified=false`, `allow_missing=true`.
- `payload/payload.img`: 117,440,512 bytes, SHA-256
  `0384a8fc4cd14c2956addd9a15084b66067ccfb419dd494a28d6465bff8dfd04`.
- `payload/payload.json` reports `hardware_tested=false`; kernel arguments
  include `native-source-storage=1`, `native-ufs-root=1`,
  `native-ufs-diagnostics=1`, `sheng-log=1`, `houji-logfs=1`,
  `houji-logfs-period=1`, `sheng-data-persist=2` and several offline
  houji display/HID/touch flags.

This is a real generated payload, but its boot path is wired to use and
write the existing `userdata` layout. It is **not** eligible for `fastboot
boot` on the data-bearing phone. Artifacts stay under the session workspace
and the private GitHub repository; they are not committed to Git.

## Read-only phone check (2026-12-20, later round)

An authorized ADB device is now visible. The running ColorOS port masks the
retail identity as OPPO `PMA110` / `ossi`, but its read-only attestation
properties identify `ro.product.model_for_attestation=23116PN5BC`,
`ro.product.device_for_attestation=shennong`,
`ro.product.manufacturer_for_attestation=Xiaomi`, and the panel is 1440x3200
at density 640. `ro.product.board=shennong`, `ro.soc.model=SM8650`, and
`ro.boot.product.hardware.sku=shennong` agree.

Observed without root or writes: Android 17 / ColorOS build
`PMA110_17.0.1.200(CN01)`, kernel `6.1.138-android14-11-wrion-sa-c17`,
slot `_b`, `ro.boot.flash.locked=0`, `ro.boot.verifiedbootstate=orange`,
`ro.boot.dynamic_partitions=true`, boot device `soc/1d84000.ufshc`.
`/proc/meminfo` reports 15,523,224 kB total; `/data` is 934 GiB with about
608 GiB available. The block by-name map includes `super`, `userdata`,
`boot_a/b`, `init_boot_a/b`, `vendor_boot_a/b`, `dtbo_a/b`, `vbmeta_a/b`
and `metadata`.

`/proc/iomem` and `/sys/firmware/fdt` are permission-denied to the ADB shell,
so this does not validate the inherited houji 8 GiB window at `0x8c0000000`
or any persistent partition change. No phone data or partition was modified.

Further read-only service queries identify the active touchscreen as
`synaptics_tcm_touch` at `/sys/devices/platform/synaptics_tcm.0`; the checked-in
DTS describes a Synaptics controller with `synaptics_spi_shennong_01.img` and
`S3910P` test-limit naming. This is the same Synaptics S3910/TCM family used by
the inherited `package/TouchProbe.cpp`, but it does not by itself verify the
GPIO wiring, IRQ, download mode, SPI mode, firmware or timing on this boot.
Display service data reports 1440x3200, 521.768 x 521.694 dpi, and modes up to
120 Hz. These are useful driver matching facts, not an iOS touch/display test.

### Read-only fastboot inventory (2026-12-20 07:35, Asia/Shanghai)

With the phone at 99% battery and the user's USB debug authorization, a brief
bootloader session returned: `product=shennong`, `unlocked=yes`,
`current-slot=b`, `is-userspace=no`, `max-download-size=805306368`.
`partition-type:userdata=f2fs`. Reported partition sizes:

| Partition | Fastboot value | Size |
| --- | --- | ---: |
| `userdata` | `0xE99F1F9000` | 934.486 GiB |
| `super` | `0x400000000` | 16 GiB |
| `metadata` | `0x4000000` | 64 MiB |
| `persist` | `0x25F9000` | 37.97 MiB |
| `logfs` | `0x800000` | 8 MiB |
| `misc` | `0x400000` | 4 MiB |

Only read-only `getvar` queries and a reboot were issued; there was no
`flash`, `erase`, slot switch, or resize. The old bundled fastboot's `reboot`
did not leave Bootloader and subsequent fastboot USB queries timed out. The
official platform-tools 37.0.3 `fastboot reboot` also reported an endpoint
timeout. The user force-restarted with the power button; Android returned with
`sys.boot_completed=1`, attestation identity still shennong, slot `_b`, and
`/data` still mounted with about 606 GiB available. Use the official tools and
do not run further bootloader experiments without a specific need and a
physical-restart plan.

The six reported partitions total about 950.6 GiB. Without a complete
partition/GPT total this does not establish whether any unallocated space is
available, and it does not justify touching `userdata`. No persistent
partition change was made.

## Provenance

This branch starts at `hannana-26/UniXNU-houji-ios27` storage
`7f433e5a8970d2574690cf55258914679d0a9b35` (2026-12-02), the last pre-GPU
baseline. Later `r101-a18` adds experimental Adreno/Metal work and requires
private GPU firmware material, so it is kept on the separate
`port/shennong-ios27` branch. The storage tree uses the iPhone17,2
`ios-27.0.1-24A446` profile and documents houji reaching iOS desktop. It is
a more useful starting point than repeating the shennong fork's blocked
four-service iPhone17,1 prelink path. Its DTS itself states that it was
copied from shennong and then changed during houji bring-up.

## Changes in this draft

- Renamed the board identity to `shennong` and the description to Xiaomi 14 Pro
  `23116PN5BC`, explicitly marked unverified.
- Renamed the defconfig and DTS to `shennong_ios27_defconfig` and
  `shennong.dts`, and updated `board.toml` references and DT model.
- Pointed the local `package.unixnu` path at the sibling `UniXNU-hannana`
  checkout, which contains the required iOS 27 profile and build support.

No hardware driver, address, firmware hash, root policy, or partition value has
been validated for shennong in this change. The inherited board flags and
package helpers still use `houji` names. The inherited `porting.toml` has not
been rewritten and cannot be used as shennong acceptance evidence.

## Unresolved before any candidate can be called shennong

1. Validate the inherited houji DTS memory window (`0x8c0000000`, 8 GiB) and its relation
   to `payload.adt.owned_memory_size = 0x200000000` against shennong firmware
   evidence. The prior shennong fork deliberately used a measured 256 MiB
   window at `0xa8000000`; do not assume the houji r74 window is valid here.
2. Validate the inherited GIC `AAPL,phandle` addition on shennong.
3. Reconcile inherited houji display, touch, backlight, UFS, PMIC and GPU
   assumptions against shennong. The full shennong DTS from the older
   `sleep1234/UniXNU-shennong` tree is a research input, not proof of correctness.
4. Obtain a macOS runner with the pinned toolchain and perform the real arm64e
   build/strict-prelink. Windows source checks cannot substitute for L3.
5. Only after a verified candidate and recovery path: identity/lock/slot checks,
   then a temporary `fastboot boot` with no persistent writes.

## Data safety constraint

The inherited design flashes an iOS root over Android `userdata`; its
`first_lba` and `last_lba` are placeholders. That path is forbidden for the
target phone because Android data must remain intact and Android must boot by
default. A separate, validated partition design and full backup/rollback plan
are prerequisites to any persistent installation.

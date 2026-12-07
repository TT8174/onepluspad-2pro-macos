<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
# OPD2413 / CN701: Android 64 GiB + macOS field report

[中文](OPD2413-701-ANDROID64.md)

Recorded on 2026-12-07 on one OnePlus Pad 2 Pro: 16 GB RAM / 512 GB, ColorOS `OPD2413_15.0.1.701(CN01)`, active slot A, unlocked bootloader.

This branch preserves the tested source [`a550875`](https://github.com/TT8174/onepluspad-2pro-macos/commit/a550875279acbd6ee6231827b4ae6afca4a9ab7c), based on upstream [`0feb2c8`](https://github.com/yzddmr6/onepluspad-2pro-macos/commit/0feb2c83a317b6e46d26c70edd964d95b2855f9d). Upstream had reached v0.6.0 at publication; that newer main was not tested on this unit. Consult the project's [installation documentation](INSTALL.en.md) and releases when choosing a version.

## Results and scope

| Check | Observed result |
| --- | --- |
| Normal macOS boot | Owner confirmed the desktop or login screen |
| Return to stock Android | Normal boot; ADB reported boot complete and stopped boot animation |
| Android userdata | Raw partition 64 GiB; filesystem `67106816 KiB`, approximately 63.998 GiB |
| Android space after initialization | Approximately 60.28 GiB available in this case; depends on setup/apps |
| Final boot image | Full-partition SHA-256 readback matched the target |
| Boot-health state | All eight PMIC request/guard bytes read back as literal zero |
| Reserved NVRAM partition | Full 8 MiB readback confirmed zero |

This is basic installation, dual-boot and capacity acceptance on one device. Complete application workflows, all peripherals, long-term stability and other firmware/capacity variants need separate verification.

## Allocation

| Partition | Actual physical capacity |
| --- | ---: |
| `userdata` | 64 GiB |
| `macos_esp` | 1 GiB |
| `macos_nvram` | 8 MiB |
| `macos_root` | 48 GiB |
| `macos_data` | 372546449408 bytes, approximately 346.96 GiB |

The project's separate Root/Data design is retained. There is no resident Linux or shared exFAT partition. Stock Android system and protected partitions remain.

This branch uses the existing `installer.android_gib = 64` in `boards/erhai/board.toml`. It is an allocation preference, not a new hardware limit; the existing policy governs both layout validation and Data capacity calculation.

Logical Data is **355277 MiB** with this allocation, versus **404427 MiB** with the old 16 GiB profile. Build the complete matching `android-macos` bundle, including BOOT, Data seed, ESP, VERSION and manifest. A GPT edit alone or reuse of the old large Data payload would mismatch. No online filesystem move or resize was performed.

## CN701 loading issue and extra prerequisites

Earlier temporary loading of a composed v4 image failed with `Invalid Parameter`. Same-version firmware analysis and loading controls support a version-metadata compatibility explanation; the device CPU's full authentication execution path was not traced.

The successful procedure explicitly used a separately prepared and qualified **701 RAM image (C1)**, using the existing `tools/installer-build` native path and parsing/sealing functions in `tools/boot-hook.py`. The RAM payload, headers and RAM rollback/flags metadata were retained; its digest footer received OS/security-patch/fingerprint AVB properties from this unit's original boot. It still uses `Algorithm NONE`, not an OEM signature.

C1 was qualified through temporary entry, v4 loading after parking, stock return and PMIC protocol checks on this unit. The generic `installer.img` in the new bundle differs from C1. Every operation explicitly supplied the qualified C1 through `--installer-image`; `--next-boot` was unset. Other devices require their own matching stock material and independent RAM qualification.

The actual procedure also used a **private host adapter**: lossless Base64 transport for the `check-default-boot` report, extra full reserved-partition SHA reads and single-operation/material binding. Disk writes still called the original installer. Neither that adapter nor C1 is distributed here, so this branch alone is not a complete qualified installation kit. Stop at preparation if those prerequisites have not been established.

## Sequence actually used

Builds ran on x86_64 Linux (WSL2/Docker); USB installation used an Apple Silicon Mac with Fastboot 37. A temporary Linux RAM environment served maintenance only; it had no resident partition.

1. Preserve this unit's original GPT, boot triplet and verification records outside the tablet, and verify a normal stock Android return. Unlocking, repartitioning and restoration erase data; handle personal files first.
2. Use the matching [`79360a9`](https://github.com/TT8174/onepluspad-2pro-macos/commit/79360a925cf80216b10bc214e874e370a52b90a1) source for the existing 16 GiB installation. Read the complete current table/identities, full boot partitions, memory map and markers; run the original restore dry preview and retain the current backup.
3. Only after the complete 64 GiB replacement bundle and matching recovery material are ready, use original `restore_android` to restore the factory layout and boot triplet. Verify independent readbacks, then normal CN701 boot, model, slot A, unlocked state, original AVB digest and boot completion.
4. On stock, run a matched dry installation preview with the 64 GiB profile, this unit's memory map, the complete bundle and C1. Then use the existing `android-macos` transaction to initialize both systems. ABL/XBL were not replaced and the bootloader was not relocked.
5. The original installer performs its temporary macOS health trial, final boot write and full SHA readback. Read the full reserved partition separately. Finally boot macOS normally, return to Android through UniXNU and read actual filesystem capacity.

**Recovery policy must match the live layout.** The 16 GiB tool refuses the 64 GiB table and the 64 GiB tool refuses the old 16 GiB table; both accept stock. Do not remove validator checks. Supply this unit's original triplet through existing `--android-backup`; keep current composed-boot backups distinct from original Android backups.

## What restoration actually proved

This unit was restored from a valid **19-entry / 16 GiB layout to its original 15-entry layout**. Partition identities, both GPT CRCs, serialized GPT, the full original boot triplet and normal CN701 return were verified.

Additional byte comparisons covered the complete 24 KiB primary and 20 KiB backup windows. The primary differed only in four protective-MBR bytes traced to gptfdisk canonicalization; GPT headers, arrays and checksums were not ignored.

The 64 GiB tool's target-table restore preview is host evidence. Actual 64 GiB installation and final RAM parsing/validation passed. **A 64 GiB-to-stock hardware restoration was not performed. Neither both-GPT corruption, damaged boot, EDL authentication nor arbitrary power-loss rescue was proved.** Ordinary restoration requires working bootloader Fastboot, matching RAM and a parseable supported GPT.

Restoring the OS and recovering personal files are separate. Restoration clears userdata/metadata and does not recover erased files. Use only this device's backups/calibration. Preserve the first error and live state, reassess recovery for that actual layout and avoid automatic repeated flashing.

## Three existing changes and validation

- `1419a4b`: require the six guard bytes to be canonical literal zero; reject torn clears or invalid encodings decoded as zero.
- `79360a9`: stop on a final boot SHA mismatch, without automatic corrective flash or reboot.
- `a550875`: set the existing Android allocation to 64 GiB, adapt capacity tests and retain the explicit 16 GiB legacy regression case.

These source commits already had independent review, corresponding build/checks and negative controls. The final 64 GiB source passed 38 installer tests and eight build-dependent host suites. The optional vendor-firmware video subcheck did not run; those suites do not constitute video-hardware or full daily-workflow acceptance. The new documentation commit is not claimed as a newly built or on-device-tested artifact.

## Remaining issue and published material

On this pinned image the owner observed sleep followed by failure to wake with a short power press. A hardware forced restart returned to Android. The capacity change did not diagnose or fix it; later upstream sleep behaviour needs separate testing.

Only source and a sanitized field summary are public. Apple system/kernel components, installation images, GPT/boot backups, identity/calibration, accounts and session logs stay local. OpenAI Codex (GPT-6) assisted preparation/review; screen observations came from the owner and capacities from device read-only measurements.

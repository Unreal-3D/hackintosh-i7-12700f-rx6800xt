# Hackintosh EFI — i7-12700F + RX 6800 XT (MacPro7,1, macOS 26)

OpenCore EFI for a desktop Hackintosh running **macOS 26.7.3 (25G342)**.
The previous macOS 15.8.1 setup is preserved on the **`macos15` branch**.

> **Before you use this:** every SMBIOS identity field in `EFI/OC/config.plist` and
> `EFI/OC/config-install.plist` is a placeholder. Generate your own with
> [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and never reuse someone else's
> serial, MLB, or UUID.

| Field | Placeholder |
|---|---|
| `SystemProductName` | `MacPro7,1` |
| `SystemSerialNumber` | `{REPLACE_SERIAL}` |
| `MLB` | `{REPLACE_MLB}` |
| `SystemUUID` | `DEADBEEF-DEAD-BEEF-DEAD-BEEFDEADBEEF` |
| `ROM` | `DE AD BE EF 00 00` (6 bytes) |

The serial and MLB placeholders are deliberately not valid Apple identities. The UUID
keeps a valid UUID shape (`DEADBEEF…`) instead of curly braces, because some tooling
parses that field as a UUID and would choke on a non-hex string. The machine still boots
with these values, but iMessage/FaceTime/App Store will not work until you generate a
real SMBIOS set. No real serial number, MLB, UUID, or MAC address is present in this
repository.

`MacPro7,1` is intentional: macOS 26 no longer accepts `iMacPro1,1`, and MacPro7,1 is one
of the few Tahoe-supported models with a discrete GPU. Do not switch this back to
`iMacPro1,1` on Tahoe.

## Hardware

| Component | Model |
|---|---|
| CPU | Intel Core i7-12700F (Alder Lake, 8 P-cores + 4 E-cores, 20 threads, **no iGPU**) |
| GPU | AMD Radeon RX 6800 XT 16 GB (Navi 21, `1002:73BF`) |
| RAM | 96 GB DDR4-3200 |
| Ethernet | Realtek RTL8125 (`RTL812xLucy.kext`) |
| Wi-Fi | Intel AX101 via `AirportItlwm.kext` 2.4.0 (laobamac macOS 26 build) |
| Bluetooth | Intel `8087:0026` via `IntelBluetoothFirmware` + `BlueToolFixup` + `BTLEAdvFixup` |
| Audio | `AppleALC.kext` + `SimpleHDA.kext`, `layout-id = 77` |
| Bootloader | OpenCore 1.0.8 RELEASE, SMBIOS `MacPro7,1` |

## What works

- Metal 3 GPU acceleration (RX 6800 XT)
- Wi-Fi (AirportItlwm, native 802.11 a/b/g/n/ac)
- Bluetooth classic + BLE (verified with a connected phone; BLE advertising requires `-btleadv`)
- Audio output/input (SimpleHDA + AppleALC layout 77)
- USB ports (USBToolBox / UTBMap)
- S3 sleep and wake (verified)
- GPU temperature and power monitoring (`RadeonSensor` + `SMCRadeonGPU`)
- Full CPU turbo (see below)

## CPU power management (important)

macOS 26 dropped `iMacPro1,1`, so this EFI uses `MacPro7,1`. MacPro7,1's stock power
profile is the Xeon W-3223, and its frequency vectors clamp an Alder Lake CPU to a low
clock (package power stuck around 20 W). The fix is:

- **CPUFriend 1.3.0** + **CPUFriendDataProvider 1.0.1** generated from Apple's
  `Mac-7BA5B2D9E42DDD94.plist` (the iMacPro1,1 profile), which restores the 12700F's
  frequency range.

Verify after boot:

```bash
sysctl machdep.xcpm.bootpst machdep.xcpm.hard_plimit_max_100mhz_ratio   # expect 49 49
ioreg -a -rn X86PlatformPlugin | python3 -c 'import sys,plistlib,hashlib; d=plistlib.loads(sys.stdin.buffer.read()); print(hashlib.sha1(d[0]["IOPlatformPowerProfile"]["FrequencyVectors"][0]).hexdigest())'
```

The loaded `FrequencyVectors` should be the iMacPro1,1 profile
(`cef93a2e5707ae250ed02d307bfa210195dfc806`), not MacPro7,1's
(`5d5a966192674f5671eb4c9d7f3dca12caea59b0`). The Geekbench 7 result is in
[`benchmarks/geekbench7.md`](benchmarks/geekbench7.md).

**IntelHybridCores 0.3.0** is enabled in the default `config.plist` (mode 2), so macOS
sees **12 physical cores (8P+4E) / 20 logical**. `CpuTopologyRebuild.kext` is present but
`Enabled=false`; the boot-arg `ctrsmt=full` is kept inert so switching back to CTR only
requires flipping that flag. `hc_tput` is **off**; it was measured on ShaderCompileWorker
and a 934-action SharpDemo rebuild and did not improve build times on this machine.
IHC hooks are tied to the 26.7.3 kernel; disable it (`Enabled=false` or `-hcoff`) before
any macOS update.

## Notable configuration

### APFS and install mode

Tahoe's APFS is handled by Apple's `apfs_aligned.efi` from Acidanthera
[OcBinaryData](https://github.com/acidanthera/OcBinaryData), loaded as a `UEFI > Drivers`
entry with `LoadEarly=false`. `UEFI > APFS > EnableJumpstart` is **off**; do not enable
both at once. `ScanPolicy=0`.

`EFI/OC/config-install.plist` is a separate profile for clean installs and major macOS
upgrades:

- `EnableJumpstart=true`
- `apfs_aligned.efi` disabled
- `-btleadv` removed
- `IntelHybridCores.kext` omitted (kernel-version-bound); `CpuTopologyRebuild` remains
  enabled in this profile. Consider disabling CTR too before a major upgrade — it has no
  kernel-version gate.

Use it only while installing/updating, then restore `config.plist` for normal boot.
Refresh `apfs_aligned.efi` from OcBinaryData after major macOS updates, and keep the old
file until the new one boots.

### Bluetooth

Load order matters:

1. `BlueToolFixup.kext`
2. `BTLEAdvFixup.kext`
3. `IntelBluetoothFirmware.kext`

`-btleadv` is **required**; without it BTLEAdvFixup does nothing and `bluetoothd` can
crash-loop on Tahoe (LE scan status 718). The 0.9.8 build matches macOS 26.7.3 (25G342);
other builds need their own BTLEAdvFixup build.

- Do **not** install `IntelBTPatcher.kext` alongside BTLEAdvFixup — both hook the same
  function and Lilu panics.
- Remove `-btleadv` before any incremental macOS update (patched `bluetoothd` pages can
  fail update validation). Re-add it after the update.
- After changing Bluetooth kexts, do a full shutdown and cold boot, not a warm reboot.

### Wi-Fi

`AirportItlwm.kext` is the **laobamac macOS 26 build**. Its version string is still 2.4.0,
but the binary is not the official OpenIntelWireless 2.4.0 release. Its `Kernel > Add`
entry is limited to `MinKernel=25.0.0`. The macOS 15 configuration on the `macos15` branch
uses the official 2.4.0 with a different kernel range.

### Audio

macOS 26 on this machine does not ship the legacy `AppleHDA.kext`; audio is provided by
`SimpleHDA.kext` 1.0.3 together with `AppleALC.kext` 1.9.9 and `layout-id = 77`. If your
codec differs, change/remove the `layout-id` under
`DeviceProperties > PciRoot(0x0)/Pci(0x1f,0x3)`.

### GPU fan curve

The custom `PP_PhmSoftPowerPlayTable` fan curve from the macOS 15 EFI is **not** included
here. It was card/VBIOS-specific and intentionally dropped for this build; the table and
its change record are preserved on the `macos15` branch (`EFI/FAN-CURVE-PPT.txt`).
Re-add it under `DeviceProperties` only for the same NAVI21 card/VBIOS.

### Boot-args and security

```
agdpmod=pikera -btleadv ctrsmt=full
```

`ctrsmt=full` is retained for the disabled CpuTopologyRebuild entry; with CTR off it is
inert. `csr-active-config = 0x0A03`, `SecureBootModel=Disabled`, `Vault=Optional`,
`ScanPolicy=0`. Debug output is off (`AppleDebug=false`, `ApplePanic=false`,
`Target=3`). FileVault was **off** during testing; test boot/unlock before enabling it
(jumpstart is off and the external APFS driver is used).

## Kexts

| Kext | Version | Notes |
|---|---|---|
| AirportItlwm | 2.4.0 | laobamac macOS 26 build |
| AppleALC | 1.9.9 | layout 77 with SimpleHDA |
| BTLEAdvFixup | 0.9.8 | requires `-btleadv`, macOS 26.7.3 build |
| BlueToolFixup | 2.7.3 | |
| CPUFriend | 1.3.0 | |
| CPUFriendDataProvider | 1.0.1 | iMacPro1,1 frequency vectors |
| CpuTopologyRebuild | 2.0.2 | disabled; `ctrsmt=full` kept inert for easy switch |
| IntelBluetoothFirmware | 2.5.3 | lshbluesky fork |
| IntelHybridCores | 0.3.0 | mode 2; 12C/20T; Tahoe kernel-bound, disable before updates |
| Lilu | 1.7.3 | nightly build (latest official release is 1.7.2) |
| NVMeFix | 1.1.4 | |
| RTL812xLucy | 1.1.3 | |
| RadeonSensor | 0.3.3 | |
| RestrictEvents | 1.1.7 | |
| SMCProcessor | 1.3.9 | |
| SMCRadeonGPU | 0.3.3 | |
| SMCSuperIO | 1.3.9 | |
| SimpleHDA | 1.0.3 | Tahoe audio helper |
| USBToolBox | 1.2.0 | |
| UTBMap | 1.1 | user-built USB port map |
| VirtualSMC | 1.3.9 | |
| WhateverGreen | 1.7.2 | |
| XHCI-unsupported | 0.9.2 | |
| UTBDefault | 1.0 | disabled; replaced by UTBMap |

## Benchmarks

macOS 26.7.3, i7-12700F, 96 GB DDR4-3200, CPUFriend active (before IntelHybridCores):

| Test | Score | Result |
|---|---|---|
| Geekbench 7 CPU single-core | **2234** | https://browser.geekbench.com/v7/cpu/968755 |
| Geekbench 7 CPU multi-core | **14233** | https://browser.geekbench.com/v7/cpu/968755 |

With IntelHybridCores 0.3.0 mode 2 the Geekbench 7 result drops to about **SC 1938 /
MC 13411** (SC −13%, MC −6%) because part of the benchmark is classified as background
and scheduled on E-cores. The pre-IHC numbers above are kept as the CPU-frequency
reference; the priority for this machine is UE5/UBT build throughput.

Reference points: macOS 15.8.3 `iMacPro1,1` scored SC 2207 / MC 12703
(https://browser.geekbench.com/v7/cpu/926063); the repo's old 15.8.1 result was
SC 2219 / MC 13134 (https://browser.geekbench.com/v7/cpu/701753). Tahoe now matches or
slightly exceeds the macOS 15 CPU scores.

GPU benchmarks (Metal 202470, OpenCL 110274) were measured on macOS 15.8.1 and have not
been re-run on Tahoe; the full tables are on the `macos15` branch.

## Repository layout

```
EFI/
  BOOT/BOOTx64.efi
  OC/
    config.plist             normal boot
    config-install.plist     install/upgrade mode (Jumpstart on, apfs_aligned off)
    ACPI/                    SSDT-EC, SSDT-PLUG-ALT, SSDT-RTCAWAC, SSDT-SBUS,
                             SSDT-USB-Reset, SSDT-USBX
    Drivers/                 HfsPlus, OpenRuntime, OpenCanopy, ResetNvramEntry,
                             apfs_aligned
    Kexts/                   24 kexts (see table)
    Resources/               OpenCanopy fonts/images/labels
benchmarks/
  geekbench7.md              macOS 26 CPU result + 15.x reference
```

The `macos15` branch contains the complete macOS 15.8.1 EFI, its GPU benchmarks, and the
`FAN-CURVE-PPT.txt` record.

## Restoring

1. Mount the target EFI system partition and back up the existing `EFI` folder.
2. Copy this `EFI` folder to the root of that partition.
3. Replace the SMBIOS placeholders in both config files with values generated for
   `MacPro7,1` (GenSMBIOS). Keep the same set in `config.plist` and
   `config-install.plist`.
4. If your audio codec is not the one this build was tuned for, adjust/remove the
   `layout-id` DeviceProperties entry.
5. Keep a bootable USB with a known-good EFI. This CPU has no iGPU, so a GPU/EFI mistake
   leaves no fallback display.

For a clean install or major upgrade, boot with `config-install.plist`, install/update,
then restore `config.plist`. For incremental updates, remove `-btleadv` first.

## Caveats after macOS updates

- `AirportItlwm`, `BTLEAdvFixup` and `SimpleHDA` are tied to the macOS build they were
  built for. A new Tahoe point release may need new builds; Wi-Fi/Bluetooth/audio are the
  first things to check.
- Refresh `apfs_aligned.efi` from OcBinaryData after APFS-related updates, and never
  enable `EnableJumpstart` while the external driver is active.
- BTLEAdvFixup is one build per macOS version; keep the `-btleadv` removal rule for
  incremental updates.
- Lilu here is a 1.7.3 nightly build. If you prefer a tagged release, use 1.7.2 and
  retest CPUFriend/Bluetooth.

## Credits

OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, CPUFriend, NVMeFix, RestrictEvents,
BlueToolFixup — [Acidanthera](https://github.com/acidanthera).
CpuTopologyRebuild — [b00t0x](https://github.com/b00t0x/CpuTopologyRebuild).
IntelHybridCores — [rodgod-rr](https://github.com/rodgod-rr/IntelHybridCores).
IntelBluetoothFirmware (2.5.x fork) — [lshbluesky](https://github.com/lshbluesky/IntelBluetoothFirmware);
original project — [OpenIntelWireless](https://github.com/OpenIntelWireless/IntelBluetoothFirmware).
BTLEAdvFixup — [retropineaple/forbiddenitlwm](https://github.com/retropineaple/forbiddenitlwm).
AirportItlwm macOS 26 build and SimpleHDA — laobamac.
RTL812xLucy — InsanelyMac community.
USBToolBox / UTBMap — [USBToolBox](https://github.com/USBToolBox).
RadeonSensor / SMCRadeonGPU — ChefKiss / Aluveitie.
`apfs_aligned.efi` / `HfsPlus.efi` — Apple, via
[Acidanthera OcBinaryData](https://github.com/acidanthera/OcBinaryData).

Third-party kexts and drivers keep their own licenses. The configuration and notes in
this repository are provided as-is, with no warranty.

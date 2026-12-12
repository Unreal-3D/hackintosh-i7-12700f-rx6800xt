# Hackintosh EFI — i7-12700F + RX 6800 XT (MacPro7,1, macOS 26)

OpenCore EFI for a desktop Hackintosh running **macOS 26.7.3 (25G342)**.

> **SMBIOS:** both config files use placeholders — `{REPLACE_SERIAL}`, `{REPLACE_MLB}`,
> `DEADBEEF-DEAD-BEEF-DEAD-BEEFDEADBEEF`, ROM `DE AD BE EF 00 00`. Generate your own
> with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS). No real serial, MLB, UUID, or
> MAC address is present in this repository. `MacPro7,1` is required; macOS 26 no longer
> accepts `iMacPro1,1`.

## Hardware and software

| Item | Value |
|---|---|
| macOS | 26.7.3 (25G342) |
| Bootloader | OpenCore 1.0.9 development build ([22e1d9b](https://github.com/dortania/build-repo/releases/tag/OpenCorePkg-22e1d9b)) |
| SMBIOS | `MacPro7,1` |
| CPU | Intel Core i7-12700F (8P + 4E, 20 threads, no iGPU) |
| GPU | AMD Radeon RX 6800 XT 16 GB (Navi 21) |
| RAM | 96 GB DDR4-3200 |
| Ethernet | Realtek RTL8125 (`RTL812xLucy.kext`) |
| Wi-Fi | Intel AX101 (`ForbiddenItlwm.kext` 0.7.0-beta.4 for Tahoe) |
| Bluetooth | Intel `8087:0026` (`IntelBluetoothFirmware` + `BlueToolFixup` + `BTLEAdvFixup`) |
| Audio | `AppleALC.kext` + `SimpleHDA.kext`, `layout-id = 77` |
| Boot-args | `agdpmod=pikera -btleadv ctrsmt=full` |

The previous EFI was tested with Metal 3 GPU acceleration, Wi-Fi, Bluetooth classic + BLE,
audio, USB, S3 sleep/wake, GPU temperature monitoring, and full CPU turbo.

## CPU power management

macOS 26 dropped `iMacPro1,1`; this EFI uses `MacPro7,1`, whose stock Xeon W-3223
frequency vectors clamp the 12700F. **CPUFriend 1.3.1** + **CPUFriendDataProvider 1.0.1**
inject the iMacPro1,1 profile (`Mac-7BA5B2D9E42DDD94.plist`) and restore the frequency
range.

Verify after boot:

```bash
sysctl machdep.xcpm.bootpst machdep.xcpm.hard_plimit_max_100mhz_ratio   # expect 49 49
```

The loaded `FrequencyVectors` should hash to
`cef93a2e5707ae250ed02d307bfa210195dfc806`, not MacPro7,1's
`5d5a966192674f5671eb4c9d7f3dca12caea59b0`:

```bash
ioreg -a -rn X86PlatformPlugin | python3 -c 'import sys,plistlib,hashlib; d=plistlib.loads(sys.stdin.buffer.read()); print(hashlib.sha1(d[0]["IOPlatformPowerProfile"]["FrequencyVectors"][0]).hexdigest())'
```

**IntelHybridCores 0.4.2** uses mode 2 with the 12700F’s 8 P-cores and 4 E-cores
(20 logical CPUs). `CpuTopologyRebuild.kext` is present but disabled; `ctrsmt=full`
is kept inert for easy switching. Disable IHC before any macOS update — it is tied to
the 26.7.3 kernel.

## Configuration

### APFS and install profile

Normal boot uses `apfs_aligned.efi` (Acidanthera OcBinaryData) with
`EnableJumpstart=false`, `LoadEarly=false`, `ScanPolicy=0`.

`config-install.plist` is for clean installs and major upgrades:
`EnableJumpstart=true`, `apfs_aligned.efi` disabled, `-btleadv` removed, and
`IntelHybridCores` omitted. Use it only while installing/updating, then restore
`config.plist`.

### GPU fan curve

`PP_PhmSoftPowerPlayTable` for the Yeston/WEIKENG NAVI21EXT D412: zero-RPM on,
fan stop at 40°C, start at 50°C (junction), minimum PWM 25%, maximum 3000 RPM.
This table is card/VBIOS-specific; remove it for a different Navi 21 card.

### Bluetooth

Load `IntelBluetoothFirmware`, then `BlueToolFixup`, `BTLEAdvFixup`, and `ForbiddenItlwm`.

- `-btleadv` is required; without it `bluetoothd` can crash-loop on Tahoe (LE scan 718).
- Do **not** install `IntelBTPatcher.kext` alongside BTLEAdvFixup — Lilu panics.
- Remove `-btleadv` before an incremental macOS update, then re-add it.
- After changing Bluetooth kexts, do a full shutdown and cold boot.

### Wi-Fi and audio

`ForbiddenItlwm.kext` comes from the 0.7.0-beta.4 Tahoe release. The bundle reports
0.7.0 and loads on Darwin 25 only (`MinKernel=25.0.0`, `MaxKernel=25.99.99`).
For AirDrop, use the normal profile with `-btleadv` and join a Wi-Fi network.
[Upstream installation notes](https://github.com/retropineaple/ForbiddenItlwm/blob/v0.7.0-beta.4/docs/INSTALL.md)

macOS 26 lacks the legacy `AppleHDA.kext`; audio uses `SimpleHDA.kext` 1.0.3 +
`AppleALC.kext` 1.9.9 with `layout-id = 77`. Adjust or remove the `layout-id` under
`DeviceProperties > PciRoot(0x0)/Pci(0x1f,0x3)` if your codec differs.

### Boot-args and security

```text
agdpmod=pikera -btleadv ctrsmt=full
```

`ctrsmt=full` is inert while CTR is disabled. `csr-active-config = 0x0A03`,
`SecureBootModel=Disabled`, `Vault=Optional`, `ScanPolicy=0`, debug output off
(`AppleDebug=false`, `ApplePanic=false`, `Target=3`). FileVault was off during testing;
test boot/unlock before enabling it.

## Kexts

| Kext | Version | Notes |
|---|---|---|
| AppleALC | 1.9.9 | layout 77 |
| BTLEAdvFixup | 0.9.13 | Tahoe build, requires `-btleadv` |
| BlueToolFixup | 2.7.3 | |
| CPUFriend | 1.3.1 | Dortania build 30c7733 |
| CPUFriendDataProvider | 1.0.1 | iMacPro1,1 vectors |
| CpuTopologyRebuild | 2.0.2 | disabled |
| ForbiddenItlwm | 0.7.0-beta.4 | Tahoe build |
| IntelBluetoothFirmware | 2.5.4 | lshbluesky fork |
| IntelHybridCores | 0.4.2 | mode 2, build 25G342 |
| Lilu | 1.7.3 | nightly |
| NVMeFix | 1.1.4 | |
| RTL812xLucy | 1.1.3 | |
| RestrictEvents | 1.1.7 | |
| SMCProcessor | 1.3.9 | |
| SMCRadeonSensors | 2.4.0 | GPU temperature via VirtualSMC |
| SMCSuperIO | 1.3.9 | |
| SimpleHDA | 1.0.3 | Tahoe stable release |
| USBToolBox | 1.2.0 | |
| UTBMap | 1.1 | USB port map |
| VirtualSMC | 1.3.9 | |
| WhateverGreen | 1.7.2 | |
| XHCI-unsupported | 0.9.2 | |
| UTBDefault | 1.0 | disabled |

## Benchmarks

Geekbench 7.1.0 results from macOS 26.7.3 with IntelHybridCores 0.3.0 in mode 2.

| Test | Score | Result |
|---|---:|---|
| CPU single-core | **2215** | https://browser.geekbench.com/v7/cpu/975580 |
| CPU multi-core | **13628** | https://browser.geekbench.com/v7/cpu/975580 |
| GPU Metal | **199635** | https://browser.geekbench.com/v7/gpu/444919 |

Detailed workload tables: [`benchmarks/geekbench7.md`](benchmarks/geekbench7.md).

## Restore

1. Mount the target EFI partition and back up the existing `EFI` folder.
2. Copy this `EFI` folder to the partition root.
3. Replace the SMBIOS placeholders in both configs with your `MacPro7,1` values.
4. Adjust `layout-id` if your audio codec differs.
5. Keep a bootable USB — this CPU has no iGPU, so a GPU/EFI mistake leaves no display.

For a clean install or major upgrade, boot with `config-install.plist`, then restore
`config.plist`. For incremental updates, remove `-btleadv` first.

## Caveats

- Check macOS build compatibility for `ForbiddenItlwm`, `BTLEAdvFixup`, `SimpleHDA`
  and `IntelHybridCores`. Verify Wi-Fi, Bluetooth, audio and `debug.hc_stat` after an update.
- Refresh `apfs_aligned.efi` after APFS-related updates; never enable `EnableJumpstart`
  while the external driver is active.
- Lilu is a 1.7.3 nightly; to use 1.7.2, retest CPUFriend and Bluetooth.

## Credits

OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, CPUFriend, NVMeFix, RestrictEvents,
BlueToolFixup — [Acidanthera](https://github.com/acidanthera).
CpuTopologyRebuild — [b00t0x](https://github.com/b00t0x/CpuTopologyRebuild).
IntelHybridCores — [rodgod-rr/IntelHybridCores 0.4.2 build for 25G342](https://github.com/rodgod-rr/IntelHybridCores/commit/42a6ab1c97).
IntelBluetoothFirmware (2.5.x fork) — [lshbluesky](https://github.com/lshbluesky/IntelBluetoothFirmware).
ForbiddenItlwm and BTLEAdvFixup — [retropineaple/ForbiddenItlwm 0.7.0-beta.4](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.7.0-beta.4).
SimpleHDA — laobamac.
RTL812xLucy — InsanelyMac community.
USBToolBox / UTBMap — [USBToolBox](https://github.com/USBToolBox).
SMCRadeonSensors — [ChefKiss 2.4.0](https://github.com/ChefKissInc/SMCRadeonSensors/releases/tag/2.4.0).
`apfs_aligned.efi` / `HfsPlus.efi` — Apple, via
[Acidanthera OcBinaryData](https://github.com/acidanthera/OcBinaryData).

Third-party kexts and drivers keep their own licenses. Configuration and notes are
provided as-is, with no warranty.

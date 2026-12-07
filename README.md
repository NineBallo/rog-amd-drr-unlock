# Unlocking Windows Dynamic Refresh Rate on ASUS ROG (AMD iGPU) laptops

**TL;DR** — The ASUS OEM ("DriverOnly ROG") AMD graphics package kills the Windows 11 **Dynamic Refresh Rate (DRR)** toggle for the built-in OLED panel and it stays dead even after upgrading over it with the generic AMD Adrenalin driver. The lock is a set of OEM-written registry values (plus a persistent Extension-driver binding) that the generic installer never cleans up. Delete them and DRR comes back — no hacks, no modded drivers.

Tested on: ASUS ROG Zephyrus (2026) — Ryzen AI 300 + Radeon 890M iGPU driving the built-in **ATNA60DL04-0** 2560×1600 240 Hz Samsung OLED (RTX 4070 dGPU present), driver chain: OEM `32.0.13022.1001` → upgraded over with generic Adrenalin 26.11.2.

## Symptoms

- Settings → Display → Advanced display shows **Dynamic refresh rate** greyed out:
  *"Dynamic refresh rate isn't supported"*
- Panel itself is fine: 240 Hz selectable, FreeSync/VRR reports "Supported by driver"
- A clean install of the generic AMD driver on a fresh OS exposes the toggle; **upgrading over the OEM driver does not** — a residual survives the upgrade

## Root cause

The OEM display INF (`u0412081.inf`, from `Graphic_DriverOnly_ROG_AMD_B_V32.0.13022.1001`) writes these values into the display adapter class key:

```
HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\0000
    DalFeatureEnablePsrSU        DWORD 0   ← the lock
    DalPSRAllowSMUOptimizations  DWORD 0
    DalReplayAllowSMUOptimizations DWORD 0
    DalDisableReplayInAC         DWORD 0
    DalSupportExternalPanelDrr   DWORD 1   (external panels only — harmless to keep)
    DalLowerHBR3PHYSSC           DWORD 1   (external DP link tuning — harmless to keep)
    ...
```

Why it kills DRR: on Strix (890M) the built-in OLED's dynamic refresh rides on **eDP PSR Selective Update / Panel Replay**. Windows builds the DRR rate list from what the driver reports for those low-power dynamic states, and with `DalFeatureEnablePsrSU=0` the driver reports the panel as incapable → *"isn't supported"*.

The residual survives upgrade-over installs because:

1. Windows driver upgrades only apply the **new** INF's entries — extra OEM values nobody claims are left in place.
2. The OEM package additionally binds its own **Extension driver** (`amduw23e.inf`, class `Extension`) to the GPU device — extension bindings are per-device state and are not replaced by upgrading the base display driver.

## Fix

From an **elevated PowerShell**:

```powershell
$cls = "HKLM:\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\0000"

# 0) back up first
reg export "HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}" class_backup.reg

# 1) remove the OEM DRR/PSR lock values (generic installs don't have these)
'DalSupportExternalPanelDrr','DalFeatureEnablePsrSU','DalPSRAllowSMUOptimizations',
'DalReplayAllowSMUOptimizations','DalDisableReplayInAC','DalVirtualizedRefreshRateSupport',
'DalLowerHBR3PHYSSC' | ForEach-Object {
  reg delete $cls /v $_ /f 2>$null
}
```

```powershell
# 2) detach + delete the OEM driver packages still in the DriverStore
#    (find the ones belonging to the OEM package: pnputil /enum-drivers | look for
#     Display, Extension "amduw23e", amdwin/amdocl SoftwareComponents at the OEM version)
pnputil /delete-driver oem13.inf /uninstall /force   # Extension driver (amduw23e.inf)
pnputil /delete-driver oem11.inf /force              # OEM display package (u0412081.inf)
pnputil /delete-driver oem22.inf /force              # OEM amdocl component
pnputil /delete-driver oem26.inf /force              # OEM amdwin component
```

*(OEM package numbers `oemNN.inf` differ per machine — match by version/provider before deleting. Never delete the package the device is currently running.)*

3. Reboot. The DRR toggle becomes live, and VRR on the internal panel reports its full 48–240 Hz range.

**Verify** — `pnputil /enum-devices /class Display` should show the AMD adapter with **no** `Extension Driver Names`, and the class key should no longer contain the values above.

## Side effects observed / expected

- DRR now drops the panel to 48–60 Hz on static content (that's the point: battery + smoothness). OLED flicker at low brightness may become visible to sensitive eyes.
- `DalSupportExternalPanelDrr` and `DalLowerHBR3PHYSSC` only affect **external** panels and can safely be re-added (one `reg add` each) if you want the OEM external-PHY tuning while keeping the DRR unlock — that's the configuration we left in place.
- Reinstalling the ASUS OEM driver **will re-apply the lock** — it's baked into their INF.
- If you ever need the old state back: import the `class_backup.reg` and reboot.

## How it was found (for the curious)

1. Swept every Windows-side candidate: `GraphicsDrivers\Configuration` caches, monitor `SMO_*` caps, cached EDID (valid checksums, genuine `ATNA60DL04-0` descriptors — not an EDID override), Settings policies. All clean.
2. String-scanned `amdkmdag.sys` — found a per-panel table containing the exact panel name and DAL knobs (`DalDrrSupport`, `[REGKEY_OVERRIDE][DRR]`, `DrrHelper::IsAdaptiveSyncDeflickerSupport`), suggesting a deliberate panel-level DRR gate.
3. Diffed **OEM INF AddReg** against the generic INF (extracted the ROG package with 7-Zip): a handful of `HKR,,` entries the generic driver never writes — PSR/Panel-Replay values sitting right there in the class key, plus the `amduw23e` Extension driver still bound to the live device.

## Disclaimer

Registry + driver-store surgery at your own risk; values are AMD-internal DAL knobs and semantics may change across driver versions. Back up the class key first. This is a field report, not an official AMD/ASUS procedure.

# CLAUDE.md — qubes-win10-gpu-driver-experiment

Guidance for Claude Code. Read this first; it's the operational orientation. Depth lives in `docs/`.

## What this is
A **Windows 10 WDDM display driver for Qubes OS**, closing the
`qubes-gui-agent-windows` "TODO: custom WDDM driver". Goal: dynamic resolution + a
native frame path that grants the guest framebuffer to dom0 (Windows `XcGnttab*` →
`MSG_SHMIMAGE` over the qubes-gui vchan), bypassing the emulated qemu-stubdom GUI.
The working driver is a kernel-mode **KMDOD**; an IddCx driver also loads here but is
not developed further. **This repo is the source of truth** (toolchain glue, scripts,
docs, IddCx sources, `um/` tools). It does **not** fix the separate >2-vCPU redraw race
(that's the `bcdedit /set groupsize 2` WARP/DWM fix, tracked elsewhere).

## Status
- **✅ KMDOD WORKS (2026-06-20).** A custom WDDM display-only miniport is the live active
  display on a Qubes/Xen Win10 22H2 HVM (`CM_PROB_NONE`): loads, starts, commits a VidPn,
  presents continuously. Built from the MS `video/KMDOD` sample with three fixes — see
  `docs/findings.md` "✅ BREAKTHROUGH":
  1. **DDI version gate** — EWDK 28000 defaults `DXGKDDI_INTERFACE_VERSION=WDDM3_2` → `DXGK_DRIVERCAPS` compiled too large → `QueryAdapterInfo(DRIVERCAPS)` `OutputDataSize < sizeof` rejection (problem 43 before VidPn). Fix: pin `DXGKDDI_INTERFACE_VERSION=0xC004` (WDDM 2.7) in the `.vcxproj` PreprocessorDefinitions.
  2. **Async-present TDR** — the sample's first present takes the async path needing a HW present-progress interrupt the stdvga lacks → "stopped responding" (problem 43 after present). Fix: force `m_SynchExecution = TRUE` (`blthw.cxx`) → synchronous CPU blt.
  3. **Sample bug** — `ExAllocatePool2` called with a POOL_TYPE instead of POOL_FLAGS → use `ExAllocatePoolZero`.
- **✅ Dynamic resolution + panel-aware tiling, stable (user-confirmed).** The KMDOD follows the dom0 window **above and below 1080p** (fixed-max contiguous primary via a fallback chain; `bdd_dmm.cxx` advertises a mode grid up to it), and **maximize *and* half-tile respect the xfce4-panel**: it pre-enumerates **8px-stepped heights near each monitor's full height at full + half widths** (no hotplug, ~4px of the work area, biased under so the panel stays visible). A `DxgkDdiEscape` + corrector gives true 0px-exact but its per-change **hotplug froze the qube** (DXGI `ACCESS_LOST` churn → WARP/vchan freeze); it and the `um/` tools are kept dormant.
- **✅ M2-K already in effect** — the unmodified gui-agent grants the OS desktop surface to dom0 over `XcGnttab` (`DesktopImageInSystemMemory` is true on the software KMDOD). No driver-side granting needed.
- **IddCx LOADS (tested 2026-11-28)** — the EWDK 28000 builds of both the LGIdd fork (`driver/`) and the MS-sample baseline (`driver-mssample/`) load on a fresh Win10 19045 guest and on `romhacking-hma-driver` (16 vCPUs, `groupsize 2`). The problem **31** / `0xD000000D` failures seen during M0 on `romhacking-hma-driver` went away after stale staged packages, test device nodes and same-named DLLs in `drivers\UMDF` were removed; which of those caused it is not isolated. Not tested: the v143 + NuGet build, IddCx as the primary display, capture from it. See `docs/findings.md` "IddCx loads on this HVM".
- **Next (optional):** 0px-exact via CCD `SetDisplayConfig`; an upstreamable original GPL-2 driver. KMDOD source stays out of this GPL repo (MS-PL); only the recipe is committed, and the working source lives on the build guest (`C:\dev\kmdod`).
- Platform limits that still hold (`docs/findings.md` "Platform constraints"): no live-KD transport (libxl rejects `tcp` serial, no KDNET-capable NIC); libxl offers only stdvga/cirrus (no qxl, no virtio-gpu).
- Milestones: `docs/plan.md` (written around the IddCx route). Results: `docs/findings.md`.

## Installing an IddCx build
Start from a clean state or the result is meaningless: `devcon remove <hwid>` for every
earlier test node, `pnputil /delete-driver oemNN.inf /uninstall /force` for every earlier
`qubesidd`/`iddsampledriver`/`echo` package, and no same-named DLL left in
`drivers\UMDF`. Keep `UmdfExtensions=IddCx0102` in the INF and a `[Manufacturer]` models
section that matches Win10 (`NT$ARCH$.10.0...22000` matches nothing there). An IddCx
monitor can attach to the desktop as an extra screen as soon as the driver loads.
IddCx version facts: Win10 2004..22H2 = IddCx 1.5; first Win11-only = 1.8;
Mode2/HDR = 1.10.

## Environment
- **Dev host:** this Qubes **mgmtvm** (AdminVM). Author + `git` here.
- **Build/test guest:** the qube **`romhacking-hma-driver`** (Win10 Pro 22H2 / 19045;
  Qubes Windows Tools; `groupsize 2`; **test-signing ON**). Build under `C:\dev\…`, staging `C:\dev\pkg`.
- **Reference upstreams (read-only)** at `~/driver-dev/`: `LookingGlass` (`idd/LGIdd` = fork
  base), `Virtual-Display-Driver` (MttVDD — Win11-only, do not fork), `qubes-gui-agent-windows`.

## Dev loop
Edit on mgmtvm → push to guest → build/install in guest:
```bash
./scripts/deploy-to-guest.sh romhacking-hma-driver ./<dir> "C:\dev\LGIdd"   # qrexec push
# then, in the guest:
guest-build.ps1 -ProjDir "C:\dev\LGIdd" -VcxProj "LGIdd.vcxproj"
guest-package-install.ps1 -ProjDir "C:\dev\LGIdd" -RelDir "x64\Release" -Inf "LGIdd.inf" -Hwid "Root\LGIdd"
```
Run guest PowerShell via base64 **UTF-16LE `-EncodedCommand`** over
`qvm-run --pass-io --no-gui <qube>` (avoids quoting/length problems); always set
`$ProgressPreference='SilentlyContinue'`. Mechanics in `docs/install-and-debug.md`.

## Toolchain
The builds that load (KMDOD and IddCx) were made with the **EWDK 28000** ISO
(`WindowsKernelModeDriver10.0` / `WindowsUserModeDriver10.0` toolsets). There is also a
no-EWDK path whose output has not been load-tested:
`toolchain/Directory.Build.{props,targets}` let a driver `.vcxproj` build under VS Build
Tools + the `Microsoft.Windows.WDK.x64` NuGet. The `.vcxproj` must use
`PlatformToolset=v143` (not `WindowsUserModeDriver10.0`). Version levers:
`IDDCX_VERSION_*` = compile/header version (may be 1.10); **`IDDCX_STUB_VERSION_*`** = the
linked stub / client version the load-gate checks (**keep ≤1.5; default 1.4**);
`UMDF_VERSION_*`. Recipe + the ~13 debugged build failures: `docs/build-toolchain.md`.

## Install gotchas (all real, hit during M0)
- `signtool` → use `/sm` (machine store) or `/sha1 <thumb>`; `/s My` searches CurrentUser → unsigned cat → publisher-unverified prompt.
- INF `UmdfLibraryVersion=$UMDFVERSION$` is **not** auto-substituted under v143 → set it to `2.25.0`, else the UMDF co-installer fails `0x57`.
- Root-enumerated driver: `pnputil /add-driver` only **stages**; `devcon install <inf> <hwid>` creates the device node + binds. (`devgen` alone leaves a generic SWD device.)
- Capture UMDF load failures: `wevtutil sl Microsoft-Windows-DriverFrameworks-UserMode/Operational /e:true` then `devcon restart <hwid>`.

## Conventions
- License **GPL-2.0-or-later** (forks LGIdd; targets qubes-gui-agent-windows). Preserve LGIdd copyright headers in forked files.
- Don't commit build outputs / NuGet packages / certs / `.pfx` (see `.gitignore`).
- Persist durable cross-session facts to the mgmtvm memory (`~/.claude/.../memory/`), not just here.

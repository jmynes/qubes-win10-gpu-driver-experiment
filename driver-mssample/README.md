# driver-mssample — MS-sample IddCx baseline

This is the Microsoft `IddSampleDriver` (Windows-driver-samples `video/IndirectDisplay`)
rebranded to Qubes / `Root\QubesIdd`, used as a **minimal IddCx baseline** next to the
LGIdd fork (`../driver/`). It compiles at IddCx 1.4 (`IDDCX_VERSION_MINOR` property = 4).

**It loads on Win10 22H2 (19045)**: its EWDK 28000 build comes up `CM_PROB_NONE` /
"Driver is running" with monitors attached, on a fresh guest and on
`romhacking-hma-driver`. Install onto a guest with no earlier IddCx packages or device
nodes — see [`../docs/findings.md`](../docs/findings.md) ("IddCx loads on this HVM"). It
is not developed further here; the repo's working driver is the KMDOD.

Notes:
- `Driver.cpp` carries temporary diagnostic instrumentation (`QLog` → the device's
  `Device Parameters` registry key, since the IddCx UMDF host runs as a
  write-restricted LOCAL SERVICE and cannot write files). Harmless; strip if reused.
- The INF is **UTF-16LE** — edit via an `iconv -f/-t UTF-16LE` round-trip, not raw
  `sed`. Install with the explicit-`AddService=WUDFRd` INF from `../driver/QubesIdd.inf`
  (the sample's `Include=WUDFRD.inf`/`Needs=` form fails `0xe0000219` via devcon here),
  and drop the `[Manufacturer]` `NT$ARCH$.10.0...22000` Win11 gate for Win10.
- Build: EWDK 28000, `WindowsUserModeDriver10.0` toolset (see `../docs/findings.md`).

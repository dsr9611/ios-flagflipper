# Vendored Terminus components

This directory contains FlagFlipper's vendored Terminus kernel read/write
backend for iOS 27. The base sources come from Terminus; this copy also
includes the enhanced Terminus integration published in
[34306/FilzaJailed27](https://github.com/34306/FilzaJailed27) (GPL-3.0),
including the exact-kernelcache patchfinder (`kpf/`), dynamic target-profile
derivation, MTE-aware store handling, and sandbox-token issuance
(`krw/sandbox_token.{h,m}`).

FlagFlipper adds the local iPhone18,1 / 24B119 and 24B156 static profiles and
the matching `zero_h18_template_10.hwx` carrier from its local Terminus
checkout, plus `App/TerminusBridge.{h,m}` for exact device gating, sandbox
token caching, and temporary kernel sessions for APFS ownership changes.

It also carries a candidate `iphone12,1` / `24A446` (iPhone 11, 27.0.1) static
profile. Its kernel addresses and H12 carrier geometry were derived from the
exact 24A446 kernelcache with the vendored KPF and independently match the
signed lara-f2 profile for the same machine/build. This row has not yet been
probed on-device through FlagFlipper, so treat it as unverified until Prepare
Access completes and a kernel read/write probe passes.

Two reliability changes from the same FilzaJailed27 work are included for
A13/H12 targets. The H11 read carrier now chooses its auxiliary relay offset
at runtime: `relay+0x28` (low half of `vm_statistics64.swapins`, checked at
`relay+0x70`) normally, or `relay+0x2c` (the high half, zero for reachable
page counts) when the device has already swapped in more than `0x40` pages and
the alternate zero fields hold. A direct-loader rejection with ANE error 57
switches the session to the compiler-clone route once and retries the load;
24A446 A13 builds use the older MPS dialect on that clone path.

Contents:

- `krw/` — Terminus KRW API, transport, target profiles, sandbox token issue
  and HWX layout parsing
- `kpf/` — exact-build kernelcache patchfinder and process/sandbox layout
  derivation
- `kaslr/` — freed-page KASLR resolver and LZFSE disclosure trigger
- `libgrabkernel2/` — Alfie CG's exact-build kernelcache downloader (MIT)
- `partial/` — Dhinak G's partial ZIP reader (MIT)
- `resources/` — the required `.hwx` ANE carrier templates
- `LICENSE.txt` — GNU General Public License v3.0 with Terminus exceptions
- `README.md` — upstream Terminus readme

Terminus is licensed under GPL-3.0 with exceptions. FlagFlipper is AGPL-3.0;
GPLv3 section 13 permits combining these works. Upstream credits and license
texts are retained here and in the repository root.

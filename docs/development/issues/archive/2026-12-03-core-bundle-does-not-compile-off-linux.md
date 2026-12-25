# The core bundle doesn't compile for x86_64-windows: O_CLOEXEC, sys_getdents64 and sys_fstat are Linux's

**Status:** ✅ **CLOSED at agnodrm 1.9.0** (2026-12-24); see the last section.
**Filed:** 2026-12-03, from soorat's Cyrius port, M9 part b (`soorat/docs/development/port-parity.md` §10.2; ledger
row L38).
**Placement:** `src/drm.cyr`. `drm_list_devices` uses `O_CLOEXEC` and `sys_getdents64`; `_drm_is_device` uses
`sys_fstat`; `drm_open` uses `O_CLOEXEC`. `dist/agnodrm-core.cyr` has them all.
**Severity:** **Medium** for soorat: x86_64 PE is one of its three targets, and its `drm` profile declares agnodrm.
**Affects:** agnodrm 1.8.1 (`e01ed0c`).

## Summary

`cyrius distlib` on soorat's `[lib.drm]` profile reports three names undefined for x86_64-windows: `O_CLOEXEC`,
`sys_getdents64` and `sys_fstat`. A Windows compile that includes `lib/agnodrm-core.cyr` fails: `O_CLOEXEC` is an
undefined variable, and the two functions are undefined. `cyrius build --win --features drm` prepends the bundle to
every compile, so a consumer whose manifest declares agnodrm can't build for Windows at all, even when its own code
calls drm only on Linux.

agnodrm already does the right thing for AGNOS. Each query has an `#ifdef CYRIUS_TARGET_AGNOS` branch returning
`Ok(0)` or `drm_err_not_supported`, because AGNOS has no DRM subsystem. Windows and macOS have none either.

## The request

The same not-supported branches for every target that isn't Linux:
- `drm_list_devices` → `Ok(0)` (no `/dev/dri`);
- `drm_open`, `drm_get_driver_version`, `drm_get_capability` → `drm_err_not_supported(…)`;

each Linux-only syscall and constant inside `#ifdef CYRIUS_TARGET_LINUX`, so the bundle compiles on every target and
answers "no DRM" off Linux. That is the contract soorat's Rust original had: on non-Linux its drm functions return an
empty list, an error and false.

## Meanwhile

soorat's `src/drm.cyr` includes the bundle only under `#ifdef CYRIUS_TARGET_LINUX` and gives Rust's non-Linux answers
elsewhere (`UPSTREAM(L38)`). Its tests build for PE without the `drm` feature, so nothing prepends the bundle.

## Close

soorat's `src/drm.cyr` drops its `#ifdef`, and its `drm` profile's tests build for PE with the feature on.

## Closed at agnodrm 1.9.0 (2026-12-24)

The seven modules that work through Linux (udev, drm, journald, netns, bootloader, update, fuse) now ask "is this Linux?"
where they asked "is this agnos?". Off Linux a list is `Ok(0)` and a request is `not_supported`, as agnos always had it.

- A program calling every public function builds for x86_64 Windows, x86_64 and arm64 macOS and agnos with no undefined name,
  from both bundles. CI builds it for each.
- `tests/tcyr/test_targets.tcyr` checks the answers: 96 pass as a Windows program under wine and 98 as an agnos one under mirshi.
  The macOS builds have not been run.
- A scratch copy of soorat with every `#ifdef CYRIUS_TARGET_LINUX` taken out of `src/drm.cyr` builds its DRM test for Windows
  with `--features drm`, and passes 16 of 16 under wine and on Linux.

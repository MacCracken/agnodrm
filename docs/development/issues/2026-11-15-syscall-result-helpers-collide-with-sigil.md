# `result_print_err`, `is_syscall_err` and `wrap_syscall` collide with sigil's: last definition wins, with different behaviour

**Status:** 🟡 **OPEN until agnodrm 2.0.0.** Since 1.9.0 (2026-12-24) a consumer of both can avoid it; see the last section.
**Filed:** 2026-11-15, from soorat's Cyrius-port probe P11:
- the probe: `soorat/scripts/probes/bundle/p11_full/`, reproduced by `bundle/run.sh p11`;
- the write-up: `soorat/docs/development/port-parity.md` §1.4, ledger row L19 in `soorat-port-plan.md`.

**Placement:** `src/error.cyr`, `result_print_err` (line 256), `is_syscall_err` (287) and `wrap_syscall` (292).
Also the `Errno` and `SysErrorKind` enums and their errno members.
**Severity:** **Medium.** A warning, not an error, but one library's callers silently run the other's code.
**Affects:** agnodrm 1.8.1 together with the stdlib's `lib/sigil.cyr` (cyrius 6.7.18), which arrives through
sandhi; selah needs sandhi. soorat's bundle has both when its `drm` and `screenshot` features are on.

## Summary

In one compile cyrius prints, for each of the three:
`warning: lib/agnodrm.cyr:277:1: duplicate fn 'result_print_err' (last definition wins; first defined in lib/sigil.cyr)`.

The functions are not copies. agnodrm's `result_print_err` calls `drm_syserr_print` and returns
`drm_syserr_errno(e)`, or, when that is 0, `drm_syserr_kind(e)`. sigil's calls `syserr_print` and returns
`syserr_errno(e)`. Whichever comes last serves both libraries' callers. Both libraries also define the `Errno`
and `SysErrorKind` enums and their members. The values agree today, so the compiler reports nothing, but they
are one edit away from diverging silently.

## Suggested fix (in agnodrm)

Give the three helpers agnodrm's own prefix (`drm_result_print_err`, `drm_is_syscall_err`, `drm_wrap_syscall`),
or make `src/error.cyr` `private` and expose only what callers outside the file need. For the enums, either
use sigil's (agnodrm already follows the agnosys convention they come from) or prefix agnodrm's members
(`DRM_ERRNO_*`). The functions are agnodrm-internal helpers ported from agnosys, so the rename shouldn't
reach agnodrm's public surface. If it does, it is agnodrm's call how to version it.

## Measure / close

`sh run.sh p11` in `soorat/scripts/probes/bundle/` reports no `duplicate fn` for these names. Alternatively, a
test that compiles agnodrm's dist together with `lib/sigil.cyr`.

## agnodrm 1.9.0 (2026-12-24): the way out, and what is left

- The three have prefixed names: `drm_result_print_err`, `drm_is_syscall_err` and `drm_wrap_syscall`. The library uses only those.
- The old names still work, and warn at each call. Taking them away breaks a caller, so that waits for 2.0.0 (roadmap, V2.0).
- **A program that holds both libraries defines `AGNODRM_PREFIXED_ONLY`**, in `[build] defines` or with `-D`, and the old names
  are not compiled: sigil's stand, for every caller. Without the define the collision is as described above, and the compiler warns.
- `scripts/audit.sh --check-names`, in the audit and in CI, compiles `dist/agnodrm.cyr` beside `lib/sigil.cyr` and fails on
  any name defined twice under the define. Without it, the same compile must report exactly these three.
- The enum members agree with sigil's by value on every target, macOS included. The compiler now warns when two definitions of
  one name differ (`redefined with conflicting value`), and the same check fails on that.

Close this when the three names are gone.

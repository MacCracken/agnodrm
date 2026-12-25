# The DRM queries allocate from the global bump heap and never free: 376 B a card a round

**Status:** ✅ **CLOSED at agnodrm 1.9.0** (2026-12-24); see the last section.
**Filed:** 2026-12-03, from soorat's Cyrius port, M9 part b (`soorat/docs/development/port-parity.md` §1.31, probe
P36; ledger row L37).
**Placement:** `src/drm.cyr`: `drm_list_devices` (each path), `_drm_is_device` (the stat buffer and a version struct,
on every `drm_open`), `drm_get_driver_version` (the version struct, the name, date and description buffers, the
`drm_verinfo`) and `drm_get_capability` (the 16-byte get-cap struct). All of them call `alloc`, the stdlib's bump
allocator, which never frees.
**Severity:** **Low** for soorat: its drm queries serve device selection and diagnostics, not frames. A long-running
program that polls, for example on hotplug, grows without bound.
**Affects:** agnodrm 1.8.1 (`e01ed0c`), `dist/agnodrm-core.cyr`.

## Measurement

A loop of 1000 rounds on the dev box (one card, `/dev/dri/card1`, amdgpu; cyrius 6.7.18). Each round is
`drm_list_devices` and, for each card, `drm_open`, `drm_get_driver_version`, `drm_get_capability(fd, DRM_CAP_PRIME)`
and `drm_close`. Over those rounds `alloc_used()` grows by **376,000 B: 376 B a round**, none of it returned.
`_agnodrm_scratch_new` / `_free` already keep `drm_list_devices`' directory buffer off the heap, so the leak is the
small allocations.

## The request

Let a caller bound the memory a query takes. Either of these would do:
- **Allocator forms:** `drm_list_devices_a(a, …)`, `drm_get_driver_version_a(a, fd)`, `drm_open` without heap use
  (the stat buffer and the version struct for `_drm_is_device` fit on the stack, as the get-cap struct does). This is
  the pattern bayan's `_a` functions use. A caller passes its arena and resets it.
- **Owned results with a free:** `drm_verinfo_free(v)` and a path list freed by the caller, the scratch structs on the
  stack.

Until then soorat copies every result into its caller's allocator. agnodrm's own allocations stay on the heap; soorat's
port notes them where it calls in (`src/drm.cyr`).

## Close

soorat's `src/drm.cyr` calls the bounded form, and a 1000-round loop shows no heap growth.

## Closed at agnodrm 1.9.0 (2026-12-24)

Each DRM query has a form ending in `_a` that takes everything it returns, an `Err`'s message included, from the caller's Allocator:
`drm_list_devices_a`, `drm_list_render_nodes_a`, `drm_open_a`, `drm_get_driver_version_a`, `drm_get_capability_a`,
`drm_supports_dumb_buffer_a` and `drm_list_connectors_a`. The working buffers are on the stack or given back, so the plain forms take from the heap only what
they return.

- 1,000 rounds of all seven and five failing calls, from an arena reset after each, leave `alloc_used()` where it was.
- 1,000 rounds of `drm_open`, `drm_get_capability` and `drm_supports_dumb_buffer` in their plain forms do too.
- A driver version is one block, and so is a connector with its modes, so `free_via` on the result returns all of it.
- With no memory a query is `Err(ENOMEM)`, and what it had taken goes back.

The other modules' queries have no `_a` form. Their results go to the current allocation scope, so a poller can wrap them in cyrius
6.7.19's `alloc_push` and `alloc_pop`; `test_integration` does that with `udev_list_devices`.

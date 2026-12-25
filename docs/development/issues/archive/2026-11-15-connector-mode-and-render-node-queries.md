# Request: read-only connector, mode and render-node queries, so soorat's `drm` module can port

**Status:** ✅ **CLOSED at agnodrm 1.9.0** (2026-12-24); see the last section. Was: open, feature request.
**Filed:** 2026-11-15, from soorat's Cyrius port (`soorat/docs/development/soorat-port-plan.md`, D8 and ledger row
L10).
**Placement:** agnodrm's DRM surface (`drm_list_devices`, `drm_open`, `drm_get_driver_version`,
`drm_get_capability`).
**Severity:** **Low.** Without it, soorat 2.0 ships a reduced `drm` module, an accepted divergence; nothing else
waits on it.
**Affects:** agnodrm 1.8.1. Its README *Limits* section says: "DRM is enumeration and two ioctls, version and
capability. There is no mode-setting. `drm_list_devices` lists `card*` nodes, not render nodes."

## What soorat 1.2.0 does (Rust, through agnosys 0.29.3)

| soorat 1.2.0 (`src/drm.rs`) | agnodrm 1.8.1 |
|---|---|
| `list_cards()` | ✅ `drm_list_devices` |
| `driver_version(card)` | ✅ `drm_get_driver_version` |
| `supports_prime(card)` | ✅ `drm_get_capability(DRM_CAP_PRIME)` |
| `list_render_nodes()`: `/dev/dri/renderD*` | ❌ |
| `list_connectors(card)`: id, type, connection state, current or preferred mode | ❌ |

## Request

Two **read-only** additions; no mode-setting and no DRM master:
1. `drm_list_render_nodes()`: the `renderD*` nodes, as `drm_list_devices` lists cards.
2. `drm_list_connectors(fd)`: `DRM_IOCTL_MODE_GETRESOURCES`, then `DRM_IOCTL_MODE_GETCONNECTOR` per connector,
   returning id, type, connection status and the mode list (or at least the preferred mode). These ioctls
   need no master on a card node. mabda already issues them internally in its native-KMS backend
   (`mabda/src/backend_native_kms.cyr`), so the struct layouts are known in Cyrius.

## Close

soorat's `drm` module ports at parity (class A on what it reports) instead of the reduced subset in its ADR
0002 row 11.

## Closed at agnodrm 1.9.0 (2026-12-24)

- `drm_list_render_nodes(arr, max)` lists `/dev/dri/renderD*`.
- `drm_list_connectors(fd, arr, max)` returns a `drm_conninfo` per connector: id, type, type number, status, the display's
  size in millimetres and every mode, each a `drm_modeinfo` with its name. `drm_conninfo_preferred_mode` picks the display's own choice,
  and `drm_connector_type_str` gives the kernel's name for a type.
- Read only: no DRM master, no mode-setting, and it never asks the kernel to probe a display.
- Not the current mode. The kernel reports that through the encoder and CRTC, which these two ioctls do not read, so the first
  mode the display marks as preferred is what a caller gets.

On an amdgpu card with 4 connectors, ids, types and statuses match `/sys/class/drm`, and the first mode of the connected one is
the first line of its `modes`. The kernel lists fewer modes to a client that has not asked for stereo or aspect-ratio modes, 42
here against 46 in sysfs. `tests/tcyr/test_drm.tcyr` repeats the comparison on any host with a card it may open.

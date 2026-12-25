# 002 — What each module does on each target

agnodrm is implemented for Linux, on x86_64 and aarch64. On agnos, Windows (x86_64) and macOS (x86_64 and arm64) both bundles
compile, and what needs Linux answers "none" or `not_supported`, so a cross-platform consumer can include one without a gate of
its own.

Linux on the two arches is one code path. `src/` has no arch gate: the stdlib's per-target `sys_*` helpers and `O_*` /
`STAT_*` names carry the differences, which is why raw syscall numbers are forbidden here. The branch that matters is
`#ifdef CYRIUS_TARGET_LINUX`: what needs a Linux kernel or a Linux tool is inside it, and every other target takes the
other arm. `util` and `error` have a few branches of their own, below.

| Module | Linux, x86_64 and aarch64 | agnos, Windows and macOS |
|---|---|---|
| error | Full | Full. On macOS the errno names hold Darwin's numbers, since that is what its syscalls answer with |
| util | Full | Full. On agnos scratch memory comes from `alloc`, so it is never given back, there are no deadlines, and `agnodrm_fsync` flushes every filesystem on a kernel older than 1.57.18 |
| udev | Full | `udev_list_devices` is `Ok(0)`, no devices. `udev_get_device_info` is `not_supported`. Parsers and `udev_validate_rule` work |
| drm | Full | `drm_list_devices` and `drm_list_render_nodes` are `Ok(0)`. Open, version, capability and connectors are `not_supported`; agnos reaches its display through bhumi. The structs, accessors and `drm_verinfo_to_json` work |
| journald | Full | `journald_send` and `journald_query` are `not_supported`; agnos logs through sakshi. Filters and parsers work |
| netns | Full | Create, destroy, `netns_run_ip` and `netns_apply_nftables_ruleset` are `not_supported`. Validators and the ruleset renderer work |
| bootloader | Full | `bootloader_detect` is `BOOT_UNKNOWN` and `bootloader_list_boot_entries` is `Ok(0)`; agnos boots through gnoboot. Parsers and validators work, and `bootloader_list_loader_entries` reads the directory it is given. On Windows it is an `Err` for a directory that holds a `.conf` name: the stdlib's `xstat` always fails there, so it cannot tell an entry file from anything else, and it refuses rather than leave one out |
| update | Full | Everything that touches a file or a slot is `not_supported`: atomic write and copy, load and save, the current slot, check, apply, switch, rollback and the two boot marks. Version compare and manifest structure checks work |
| fuse | Full | `fuse_is_available` is 0, and a mount list is empty. Mount, unmount and `fuse_validate_mountpoint` are `not_supported` |

The split between `Ok(0)` and `not_supported` is deliberate. A question with an honest answer off Linux, such as how many DRM
cards there are, gets it. A request that cannot be carried out is refused.

## What is proved on each target

- **Linux x86_64:** everything. Every gate and every test runs here. The DRM queries run against a model of the kernel on any
  host, and against the real one where there is a card the test may open.
- **Linux aarch64:** the tests and fuzz harnesses run under `qemu-aarch64` in CI and in release. qemu-user does not translate
  every ioctl, so DRM's `GET_CAP` and the connector ioctls read `ENOTTY` there. The tests accept `ENOTTY` from those calls on
  any host, since nothing detects emulation, and the block is skipped with no node to open.
- **Every other target, compiled:** `scripts/gen-api-probe.sh` calls every public fn, so each lane proves every arm compiles and
  every call resolves. CI, release and `scripts/audit.sh` build it for agnos, Windows and both macOS arches.
- **Windows and agnos, answers:** `tests/tcyr/test_targets.tcyr` calls every fn the right-hand column names as empty, refused or
  different, and a parser or validator of each module that has one. What the column says of `util` on agnos is read from the code
  and the stdlib, not tested. `scripts/audit.sh` runs the test as a Windows program where there is a wine. Its agnos build passes
  under mirshi, run by hand at 1.9.0. Neither has been run on the real system.
- **macOS:** compiled only. Nothing here has run on it.

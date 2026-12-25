# Capacity Baseline

> Snapshot of Cyrius compiler table utilization across representative agnosys
> builds. Captured at **1.2.5** with **Cyrius 5.10.44** (initial 1.2.1 capture
> still holds — no agnosys source changes between 1.2.1 and 1.2.5; the cyrius
> 5.10.19 → 5.10.44 toolchain refresh is the only delta). Refreshed each
> minor bump. The 85% gate (`cyrius capacity --check`) is enforced on every
> CI build.
>
> Note on table-size growth: Cyrius 5.10.x bumped several table ceilings vs the
> original 1.0.0 baseline (`fixup_table` 16,384 → 262,144; `string_data` 262,144
> → 2,097,152). Percentages here use the current ceilings.

Numbers come from `CYRIUS_STATS=1 cyrius build <src> <out>`.

> **Refresh note (1.9.0, 2026-12-24, Cyrius 6.7.24).** `src/main.cyr`: fn_table 1,148 / 131,072, identifiers 29,372 / 8,388,608, var_table 562 / 1,048,576, fixup_table 1,570 / 1,048,576, string_data 5,001 / 2,097,152, code_size 213,360 / 67,108,864, fn_name_hash 1,148 / 4,096 slots (28%), max probe 4. All under the 85% gate. The stdlib brought by the pin and the new DRM queries both add functions.
>
> **Refresh note (1.7.2, 2026-11-05, Cyrius 6.7.18).** `src/main.cyr`: fn_table 891 / 131,072, identifiers 22,881 / 8,388,608, var_table 504 / 1,048,576, fixup_table 1,319 / 1,048,576, string_data 4,527 / 2,097,152, code_size 220,536 / 67,108,864, fn_name_hash 891 / 4,096 slots (22%), max probe 4. All under the 85% gate.
>
> **Refresh note (1.7.1, 2026-11-05, Cyrius 6.7.18).** The gate build now measures as below. No ceiling moved.
> `fn_name_hash` is still the highest-utilization table, at 21%, and its max probe is now 4.
>
> | Build | fn_table | identifiers | var_table | fixup_table | string_data | code_size | fn_name_hash |
> |-------|---------:|------------:|----------:|------------:|------------:|----------:|-------------:|
> | `src/main.cyr` (device-model smoke: error+util+udev+drm) | 867 / 131 072 · <1% | 22 298 / 8 388 608 · <1% | 488 / 1 048 576 · <1% | 1 254 / 1 048 576 · <1% | 3 683 / 2 097 152 · <1% | 212 248 / 67 108 864 · <1% | 867 / 4 096 · 21% (max probe 4) |
>
> The 1.7.0 note below is kept as history.

> **Refresh note (1.7.0, 2026-11-05, Cyrius 6.7.9).** The gate build now measures as below. No ceiling moved.
> `fn_name_hash` is still the highest-utilization table, at 21%.
>
> | Build | fn_table | identifiers | var_table | fixup_table | string_data | code_size | fn_name_hash |
> |-------|---------:|------------:|----------:|------------:|------------:|----------:|-------------:|
> | `src/main.cyr` (device-model smoke: error+util+udev+drm) | 841 / 131 072 · <1% | 21 849 / 8 388 608 · <1% | 485 / 1 048 576 · <1% | 1 282 / 1 048 576 · <1% | 3 683 / 2 097 152 · <1% | 210 912 / 67 108 864 · <1% | 841 / 4 096 · 21% (max probe 3) |
>
> The 1.6.3 note below is kept as history.

> **Refresh note (1.6.3, 2026-11-05, Cyrius 6.6.20).** The gate build now measures as below. No
> ceiling moved; counts rose with the 6.6.20 stdlib snapshot (+177 fns, +57 vars against 1.6.2), and
> agnodrm's own sources did not change. `fn_name_hash` is still the highest-utilization table, at 20%.
>
> | Build | fn_table | identifiers | var_table | fixup_table | string_data | code_size | fn_name_hash |
> |-------|---------:|------------:|----------:|------------:|------------:|----------:|-------------:|
> | `src/main.cyr` (device-model smoke: error+util+udev+drm) | 835 / 131 072 · <1% | 21 613 / 8 388 608 · <1% | 481 / 1 048 576 · <1% | 1 272 / 1 048 576 · <1% | 3 677 / 2 097 152 · <1% | 209 200 / 67 108 864 · <1% | 835 / 4 096 · 20% (max probe 3) |
>
> The 1.6.1 note below is kept as history.

> **Refresh note (1.6.1, 2026-09-22, Cyrius 6.6.6).** The gate build now measures as below.
> Ceilings grew again in 6.6.x, already by the 6.6.2 pin 1.6.0 shipped on, which recorded no
> refresh: `fn_table` 32,768 → 131,072, `identifiers` 524,288 → 8,388,608, and `var_table`
> 8,192 → 1,048,576. The compiler also reports a **`fn_name_hash`** table now: 658 of
> 4,096 slots, max probe 3. At 16% it is the highest-utilization table, still far under the
> 85% gate. Every other table is under 1%. Counts rose against 1.5.2's row with the
> 6.6.6 stdlib snapshot: +55 fns, +33 vars.
>
> | Build | fn_table | identifiers | var_table | fixup_table | string_data | code_size | fn_name_hash |
> |-------|---------:|------------:|----------:|------------:|------------:|----------:|-------------:|
> | `src/main.cyr` (device-model smoke: error+util+udev+drm) | 658 / 131 072 · <1% | 17 689 / 8 388 608 · <1% | 426 / 1 048 576 · <1% | 1 016 / 1 048 576 · <1% | 2 492 / 2 097 152 · <1% | 145 056 / 67 108 864 · <1% | 658 / 4 096 · 16% |
>
> The 1.5.2 note below is kept as history.

> **Refresh note (1.5.2, 2026-08-24, Cyrius 6.5.35).** The gate build's current
> numbers are below. The per-profile tables further down **predate the 1.4.4
> decomposition** — they measure the old 20-module `agnosys` surface and the
> `security` / `storage` / `trust` / `system` profile bundles, none of which
> exist any more (only `[lib.core]` survives). They are kept as history; a full
> rewrite against the 9-module surface is a closeout-pass item, not a patch-bump
> one. Note also that 6.5.x raised several ceilings again: `fn_table`
> 8,192 → 32,768, `identifiers` 131,072 → 524,288, `fixup_table`
> 262,144 → 1,048,576, `code_size` 1,048,576 → 67,108,864.
>
> | Build | fn_table | identifiers | var_table | fixup_table | string_data | code_size |
> |-------|---------:|------------:|----------:|------------:|------------:|----------:|
> | `src/main.cyr` (device-model smoke: error+util+udev+drm) | 603 / 32 768 · 2% | 16 191 / 524 288 · 3% | 393 / 8 192 · 5% | 928 / 1 048 576 · <1% | 2 077 / 2 097 152 · <1% | 133 712 / 67 108 864 · <1% |
>
> Highest utilization is `var_table` at 5% — the only table whose ceiling did
> not grow in 6.5.x, and still far under the 85% gate.


## Builds measured

All measurements are **core-then-profile** — i.e. consumers are expected to include `dist/agnosys-core.cyr` plus their domain profile. Standalone profile measurements would fail compile (security needs core's `ENOSYS`, system needs core's `SYS_SOCKET_NR`, etc. — by design).

| Build | fn_table | identifiers | var_table | fixup_table | string_data | code_size |
|-------|---------:|------------:|----------:|------------:|------------:|----------:|
| `src/main.cyr` (live core demo, 3 modules: error+syscall+security) | 415 / 4 096 · 10% | 10 714 / 131 072 · 8% | 325 / 8 192 · 4% | 854 / 262 144 · <1% | 1 494 / 2 097 152 · <1% | 92 208 / 1 048 576 · 9% |
| `dist/agnosys-core.cyr` (core profile alone — error + syscall + logging + arch peers) | 543 / 4 096 · 13% | 12 901 / 131 072 · 10% | 363 / 8 192 · 4% | 1 379 / 262 144 · <1% | 1 355 / 2 097 152 · <1% | 140 512 / 1 048 576 · 13% |
| core + security (kavach / aegis / shakti / libro consumer pattern) | 696 / 4 096 · 17% | 18 666 / 131 072 · 14% | 438 / 8 192 · 5% | 1 977 / 262 144 · <1% | 5 079 / 2 097 152 · <1% | 191 864 / 1 048 576 · 18% |
| core + storage (stiva / ark consumer pattern) | 653 / 4 096 · 16% | 16 687 / 131 072 · 13% | 390 / 8 192 · 5% | 1 693 / 262 144 · <1% | 3 693 / 2 097 152 · <1% | 175 224 / 1 048 576 · 17% |
| core + trust (sigil / daimon / hoosh consumer pattern) | 699 / 4 096 · 17% | 18 840 / 131 072 · 14% | 407 / 8 192 · 5% | 1 763 / 262 144 · <1% | 4 542 / 2 097 152 · <1% | 197 312 / 1 048 576 · 19% |
| core + system (argonaut / yukti / soorat / nein consumer pattern) | 810 / 4 096 · 20% | 22 967 / 131 072 · 18% | 459 / 8 192 · 6% | 2 062 / 262 144 · <1% | 5 750 / 2 097 152 · <1% | 219 512 / 1 048 576 · 21% |
| `dist/agnosys.cyr` (full bundle, all 20 modules) | 1 229 / 4 096 · 30% | 38 004 / 131 072 · 29% | 605 / 8 192 · 7% | 3 358 / 262 144 · 1% | 14 917 / 2 097 152 · 1% | 362 016 / 1 048 576 · 35% |

Highest utilization: **code_size 35%** and **fn_table 30%**, both on the full bundle. Every individual core+profile combination stays under 25% across every table — well within the 85% gate, with substantial headroom for V1.2.x or V1.3.x growth.

## Gate

CI runs `cyrius capacity --check src/main.cyr` and fails if any table crosses 85%. Per-profile and full-bundle numbers above are for visibility, not a gate — consumers that include a profile bundle (or the full one) should monitor these locally.

## Regenerate

```sh
# Live core demo (the gate's actual measurement)
cyrius capacity --check src/main.cyr

# Any source file with full stats (the form used to populate this table)
CYRIUS_STATS=1 cyrius build src/main.cyr build/agnosys

# Profile-bundle measurements: consumer needs core + profile + a tiny main wiring.
# Sample wiring in /tmp/cap_meas/ during the 1.2.1 capacity refresh:
#   include "lib/<all consumed stdlib>"
#   include "<repo>/dist/agnosys-core.cyr"
#   include "<repo>/dist/agnosys-<profile>.cyr"
#   fn main() { return 0; }
#   var exit_code = main(); syscall(60, exit_code);
```

## Historical baseline (1.0.0 — Cyrius 5.2.0)

For comparison; superseded by the 1.2.1 numbers above:

| Build | fn_table | identifiers | var_table | fixup_table | string_data | code_size |
|-------|---------:|------------:|----------:|------------:|------------:|----------:|
| `src/main.cyr` (core demo, 3 modules) | 289 / 4096 · 7% | 8 027 / 131 072 · 6% | 296 / 8192 · 4% | 851 / 16 384 · 5% | 1 349 / 262 144 · 1% | 64 000 / 1 048 576 · 6% |
| Consumer pattern (security only) | 236 / 4096 · 6% | 6 788 / 131 072 · 5% | 248 / 8192 · 3% | 697 / 16 384 · 4% | 1 095 / 262 144 · 0% | 50 240 / 1 048 576 · 5% |
| `dist/agnosys.cyr` (full bundle) | 804 / 4096 · 20% | 26 627 / 131 072 · 20% | 883 / 8192 · 11% | 5 227 / 16 384 · 32% | 12 453 / 262 144 · 5% | 444 648 / 1 048 576 · 42% |

The 1.2.1 numbers are higher in absolute fn_table / identifiers (V1.1.0 added 174 derive-emitted fns; V1.1.12 added 14 more for Serialize) but lower in `code_size` percentage (cyrius 5.10.x DCE eats more dead code than 5.2.0; the full bundle is now 35% vs 42%). The `var_table` dropped from 11% to 7% — V1.1.x's typed-struct migrations replaced many heap-allocated globals with per-fn-scope locals.

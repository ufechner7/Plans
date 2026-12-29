<!--
SPDX-FileCopyrightText: 2026 Uwe Fechner
SPDX-License-Identifier: MIT
-->

# Move to the new angle conventions of KiteUtils

Status of the facts below: 2026-12-27; releases and steps 1 to 3 updated on 2026-12-28.

## Goal

KiteModels, KiteControllers and KiteViewers use the angle conventions and the per-wing fields of the current KiteUtils.
The simulated flights do not change, only the numbers that describe them.

This covers the KiteModels pull requests #354 (KiteUtils 0.14), #357 (compat bump by Dependabot) and #362 (heading and
course), KiteControllers #90 and KiteViewers #69.

## What changes for the user

| Quantity | Today (KiteUtils 0.13) | New | Since |
|---|---|---|---|
| `calc_azimuth_east` | clockwise from above; kite due north: -90° | anti-clockwise; kite due north: +90° | KiteUtils 0.14.0 |
| elevation, azimuth, heading, course, AoA in `SysState` | one value | one per wing (`elevations`, ...); the old names still read and write wing 1 | 0.14.1 |
| the same in a `Logger` | `logger.elevation_vec` | `logger.elevations_vec`, one list per time step; the old name is an error | 0.14.1 |
| heading, course | zero to zenith, positive to the **left** seen from the ground station | zero to zenith, positive to the **right** | KiteUtils #195, not merged |
| `calc_heading(s; upwind_dir_, neg_azimuth)`, `calc_course(s, neg_azimuth)` | keywords accepted | removed; an old call is an error | KiteModels #362 |
| `headings`, `heading_rates` in `settings.yaml` | positive to the left | positive to the right | KiteModels #362 |
| `heading_upper_turn` in `fpp_settings*.yaml` | 335° | 25° (360° minus the old value) | KiteControllers #90 |

Not changed: the azimuth in the wind frame (`calc_azimuth`, `SysState.azimuth`), the elevation, the orientation
quaternion, and the direction in which a positive steering signal turns the kite (left).

## Decisions

1. **The KiteUtils release with #195 must be 0.15.0, not 0.14.3.** It flips a sign without an error. As 0.14.3 it would
   reach every package that allows 0.14, also those not adapted yet.
2. **A package that depends on a sign allows exactly one KiteUtils minor version.** KiteModels and KiteControllers get
   `KiteUtils = "0.15"`. Packages that never use a heading or `azimuth_east` may allow several versions. This is why
   #357 (`"0.13, 0.14"`) must not be merged.
3. **Users see one sign change, not two.** #354 is merged to `main` first, but KiteModels is not released until #362 is
   in as well.
4. **Release the current `main` of KiteModels before that, as 0.14.0** (decided), still on KiteUtils 0.13. It has breaking
   changes of the simulation results (#347, #360). Released separately, a different result can be traced to the
   physics or to the signs.

| Package | On 2026-12-27 | Before the change | With the new conventions |
|---|---|---|---|
| KiteUtils | 0.14.2 | - | 0.15.0 |
| KiteViewers | 0.7.0 | 0.7.1 (allows 0.14), released | 0.7.2 (allows 0.15) |
| KiteModels | 0.13.2 | 0.14.0 (KiteUtils 0.13), released | 0.15.0 |
| KiteControllers | 0.4.2 | 0.5.0 (KiteModels 0.14, Julia 1.13 and 1.14), released | next breaking version |

## Step 1: release what is ready

- [x] KiteControllers: merge #87 (Julia 1.14, drops 1.12).
- [x] KiteModels: release `main` as 0.14.0.
- [x] KiteControllers: allow `KiteModels = "0.14"` in `examples` and `test`. Released as 0.5.0.
- [x] KiteControllers: run the reference flights with KiteModels 0.14 and keep their output: it is the reference for
      everything below. Stored on 2026-12-27, see [Reference flights](#reference-flights).
- [x] KiteViewers: release 0.7.1, which allows KiteUtils 0.14. The default manifest for Julia 1.12 is gone.

## Step 2: KiteModels on KiteUtils 0.14 (#354)

**Done:** #354 was merged on 2026-12-28 (c1083b7d) and #357 is closed. The test suite passed on Julia 1.13 and 1.14.
The full CI run on `main` passed as well, except for macOS, where GitHub had no free runner.
KiteModels is not released until #362 is merged too.

KiteViewers 0.7.1, the last missing release, is out since 2026-12-28. KitePodModels 0.4.3, WinchModels 0.3.14, WinchControllers 0.6.6 and
AtmosphericModels 0.3.14 already allow KiteUtils 0.14.

- [x] Merge `main` into the branch. Only `CHANGELOG.md` conflicts; the entries go below `### Unreleased`.
- [x] `KiteUtils = "0.14.1"`. The per-wing fields do not exist in 0.14.0. The same bound in `docs/Project.toml`, where the
      long list of old versions goes away.
- [x] **`KiteGeometry = "0.8.3"`, new since #327.** The current bound `"0.3.2"` cannot be combined with KiteUtils 0.14;
      KiteGeometry allows it from 0.4.0 on. No change of the code was needed in a trial (see below).
- [x] Update both default manifests (Julia 1.13 and 1.14).
- [x] Merge, close #357, do not release yet.

Trial with the current `main`, KiteUtils 0.14.2, KiteGeometry 0.8.3 and Julia 1.14, without #354: the tests of the system
definition, the azimuth, the orientation and the initial heading pass. In `test-update-sys-state.jl` one test fails with
`KeyError: key "elevation" not found`, which #354 fixes. The rest of the suite was not run.

## Step 3: KiteUtils 0.15.0

- [x] Review and merge #195. Merged on 2026-12-28 (4728c6c).
- [x] Decide #196: `fromW2SE` becomes `fromENU2SE`, following the naming convention `from<Source>2<Target>`; the old name
      stays as a deprecated alias. `calc_heading_w` and `fromEG2W` are removed; no package of OpenSourceAWE uses them.
- [x] Merge #206, which implements #196, before the release. Later the removal would need another breaking one.
- [x] Release as 0.15.0: set the version in `Project.toml`, and the version and date in the changelog. Registered on
      2026-12-28.
- [x] Allow 0.15 and release a patch version: KitePodModels, WinchModels, WinchControllers, AtmosphericModels,
      KiteViewers. The first four do not use a heading, a course or `azimuth_east` in `src`, so only the bound changes.
      Registered on 2026-12-28: KitePodModels 0.4.4, WinchModels 0.3.15, WinchControllers 0.6.7, AtmosphericModels 0.3.15,
      KiteViewers 0.7.2.
- [x] KiteGeometry: #71 removes its own `calc_heading` and uses that of KiteUtils. It needs a release that allows 0.15,
      because KiteModels depends on it. #71 has conflicts. If it takes too long, a release that only allows 0.15 is
      enough, because KiteGeometry's own heading does not come from KiteUtils. Done with 0.8.4,
      registered on 2026-12-28; #71 stays open.

## Step 4: KiteModels, heading and course (#362)

- [x] After #354 is merged, change the base of #362 to `main` and merge `main`. Conflicts: `CHANGELOG.md`,
      `examples/test_heading.jl` and `test/test-orientation.jl`.
- [x] `KiteUtils = "0.15"`, the bounds of the packages from step 3, both default manifests.
- [x] Reference values that were added to `main` after the branch was made may have the old sign. The suite shows them.
      The suite passes on Julia 1.14 (2026-12-28).
- [x] Changelog: one BREAKING section with the table above and what to do: negate `headings` and `heading_rates` in your
      own `settings.yaml`, remove `neg_azimuth` and `upwind_dir_`, negate a heading you pass to a controller.
- [x] Release as 0.15.0, after KiteControllers was tested with the branch (step 5). Registered 2026-12-29.

## Step 5: KiteControllers (#90)

- [x] Merge `main` (it contains #87). Only `CHANGELOG.md` conflicts. (2026-12-28)
- [x] `KiteUtils = "0.15"` in `Project.toml` and `lib/KitePlots/Project.toml`, `KiteModels = "0.15"` in `examples` and
      `test`.
- [x] Both default manifests (2026-12-29).
- [x] Missing in #90, done 2026-12-28:
  - `lib/KitePlots/src/plot_functions.jl:65` and `:78` plot `-heading` as `psi`. The minus sign has to go, otherwise the
    curve is mirrored against `chi_set`.
  - `test/test_flightpathcontroller3.jl:74` still passes `-psi, -chi` to `on_est_sysstate`.
  - `test/test_fpc_low_right.jl` takes its first heading and course from the old log `failure_low_right.arrow2`. #90
    removes the minus sign for the whole loop. No negation is needed: the azimuth of this log has the opposite sign, too,
    so the three values together are a consistent mirror image, which fits the attractor.
  - `data/transition.arrow2` is also in the old convention (azimuth, heading and course). `data/README.md` says so.
- [x] Not changed on purpose: `azimuth = -calc_azimuth(...)` and `steering = -calc_steering(...)` in the examples. The
      wind-frame azimuth and the output of `calc_steering` keep their signs.
- [x] The examples now steer on the geometric heading. The option `neg_azimuth=true` gave a value a few degrees off. This is
      a real change: the average power moves by -0.8 % (hydra10_951), -0.2 % (hydra20_600_TI0) and +0.6 % (hydra20_426)
      according to #90. The learned corrections (`corr_vec`) were fitted with the old value; learn them again only if the
      figure of eight gets worse. Measured with #362 on 2026-12-28: -0.8 %, -0.2 %, +0.6 % and -0.5 % (hydra20_920).
      hydra20_426 turns about 60 m lower at the top of each cycle (430 m instead of 490 m).
- [x] Release as 0.6.0. Registered 2026-12-29. It also rejects a settings file with `heading_upper_turn > 180`.

## Step 6: KiteViewers

The code does not change. The viewer shows the heading, the course and the azimuth of the state it is given, so the display
follows KiteModels.

Done in KiteViewers #79, merged 2026-12-29:

- [x] The bound for 0.15 (step 3), and `KiteModels = "0.15"` in `examples` and `test`. The draft #76, which removed
      the circular dependency on KiteModels, is not continued (decided 2026-12-29).
- [x] New test: a kite that is parked due north has an `azimuth_east` of +90°. The old test has a tolerance of 10° close to
      the east axis, so it does not notice a wrong sign.
- [x] `data/tmp_parking.arrow` is noted in `data/README.md`. Its heading already follows the new convention; its azimuth has
      the opposite sign, and its course is shifted by 180°.
- [x] `examples/show_messages.jl` (#70) fills the state by field name.
- [ ] Merge and release. Merged; the registration of 0.7.3 is pending (2026-12-29).

## Verification

Before each release, on Julia 1.14 locally and on 1.13 in CI:

- [x] The full test suites of KiteModels and KiteControllers.
- [x] Sign tests, in KiteModels (the last two were missing; KiteModels #381, merged 2026-12-29):
  - a kite due north has `calc_azimuth_east` = +90°;
  - the nose to zenith gives heading 0 for several wind directions;
  - the nose to the right seen from the ground station gives +90°, also with the kite away from the wind axis;
  - a kite that flies nose first has the same heading and course;
  - positive steering gives a negative heading rate.
- [x] Reference flights: `examples/batch_pilot.jl` for `hydra10_951`, `hydra20_426`, `hydra20_600_TI0` and `hydra20_920`.
  - KiteModels alone (steps 2 and 4), same steering commands: positions and forces as before, the heading mirrored. The
    author of #362 reports identical flights for KPS4. KPS3 looping flights drift apart after some steps, so compare them
    over a short time only.
  - Closed loop (step 5): the average power within 1 %, no crash. Do not judge by the minimum height of `hydra20_426`; it
    jumps between 74 m and 107 m for a change of the wind of 0.1 %.
- [x] Parking: `parking_4p.jl` and `parking_wind_dir.jl` keep the kite at the set azimuth for several wind directions.
- [x] Autopilot with the viewer: a kite turning to the right shows an increasing heading (checked by Uwe, 2026-12-29).
- [x] A log and a `save_state` file written with KiteUtils 0.13 still load. Their headings keep the old sign. A model that
      is started from such a state file has the new sign, because it is built from the positions (checked 2026-12-29).

### Reference flights

The flights with the old conventions are stored in the KiteControllers.jl checkout, in the folder
`output/reference-kitemodels-0.14.0/`. For each project it has the log `batch-<project>.arrow` and the key figures
`batch-<project>_stats.yaml`; `README.txt` has the versions. Git ignores `output/`, so the folder exists only on the
machine where the flights were run (`/home/ufechner/repos/KiteControllers.jl`). Do not delete it before step 5 is done.

Run on 2026-12-27 with `examples/batch_pilot.jl`, 1000 s of simulated time, KiteControllers a5f4c7b, KiteModels 0.14.0,
KiteUtils 0.13 and Julia 1.14.0-rc1 on Linux. `src`, `lib`, `data` and the example scripts of KiteControllers 0.5.0 are the
same as in a5f4c7b. All flights ended without an error:

| Project | Average power [W] | Cycles | Max. force [N] | Min. height [m] | Max. height [m] |
|---|---|---|---|---|---|
| hydra10_951 | 4824.96 | 4 | 3788.53 | 48.25 | 407.52 |
| hydra20_426 | 5984.69 | 3 | 5291.64 | 73.56 | 499.65 |
| hydra20_600_TI0 | 13211.04 | 4 | 7818.32 | 117.93 | 512.35 |
| hydra20_920 | 11320.08 | 4 | 7803.25 | 110.07 | 517.42 |

`batch_pilot.jl` writes new results to `output/batch-*` and does not touch the reference folder. The `batch-*` files that are
directly in `output/` are from June to November 2026, made before KiteModels 0.14.0; do not use them as the reference.

## Risks

- **Silent sign errors in the code and data of users.** Removed keywords give an error, but a negated heading, a nonzero
  `headings` entry or `heading_upper_turn: 335` in a user's own file does not. The planner could reject
  `heading_upper_turn > 180` with a clear message; this is a small addition to #90 and recommended.
- **Old logs look mirrored.** `load_log` does not convert the heading and the course. An `.arrow` log written by KiteUtils
  0.13 or later has the version in its metadata (`load_log(name).metadata["kiteutils_version"]`), so old and new logs can be
  told apart. An automatic conversion is not safe, because SymbolicAWEModels already uses the new sign. The changelog of
  #195 mentions it.
- **Many small releases.** Six packages have to allow KiteUtils 0.15 before #362 can be tested in CI. Until then test with
  local checkouts.

## Other packages

They need the same change later and do not block this plan: V3Kite (#97, #99), which still allows only KiteUtils 0.13,
SymbolicAWEModels (#455), which allows 0.14.2 and later 0.14 versions, and HybridWings, which allows only 0.11.9 and later
0.11 versions; its `calc_heading` passes a wind direction and has to be adapted.

## Open questions

1. Is KiteUtils 0.15.0 the right number for the release with #195 (decision 1)?
2. Should the planner reject `heading_upper_turn > 180` (Risks)?

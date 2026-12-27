# Plan: SingleLineKites.jl

A Julia package that simulates any kite flown on one main tether with a kite control
unit (KCU) below the bridle. It starts as a copy of V3Kite.jl, pull request
[87](https://github.com/OpenSourceAWE/V3Kite.jl/pull/87) at commit `801efcf`, keeps only
the plant (load a kite, settle it, step it, read its state), and runs on
[SymbolicAWEModels2.jl](https://github.com/ufechner7/SymbolicAWEModels2.jl) instead of
SymbolicAWEModels.jl.

Status: proposal, nothing implemented. It is based on reading the sources of V3Kite and
of SymbolicAWEModels2 at commit `5ecf990`; no simulation was run for it.

## Goal

1. A new kite needs data files only, no Julia code.
2. `src/` shrinks from about 7,600 lines to roughly 2,500, and the 2,350-line Makie
   extension goes.
3. The V3 kite flies as in V3Kite.jl, within the limits given under "Comparison with
   V3Kite".
4. `init` and `step!` stay close to V3Kite, so that SimpleKiteControllers.jl and
   RobustKiteControllers.jl can switch over with few changes.

**In scope:** one winch, one winched tether, a KCU point, two steering tapes, an optional
depower tape, a wing of points with `ContinuousAero`.

**Out of scope:** beam wings, flight replay and other validation against flight data (all
of these stay in V3Kite.jl), kites steered from the ground with several tethers
(RamAirKites.jl), winch and flight controllers (WinchControllers.jl,
SimpleKiteControllers.jl).

## What SymbolicAWEModels2 changes

V3Kite's `main` branch reads and writes the fields of a `SystemStructure` directly;
SymbolicAWEModels2 has none. It has a `definition`, and the values of a run are accessed
by name with `run_value` and `set_run_value!`. V3Kite's pull request 87 already makes this
change, for the main branch of SymbolicAWEModels, and is therefore the starting point. It
also brings KiteUtils 0.14, whose azimuth runs anti-clockwise seen from above, and the key
`dynamics_type` in the geometry files. It is still an open draft, so later changes there
must be taken over by hand.

What remains is mainly settling, the model cache and the options that SymbolicAWEModels2
does not have. The table compares V3Kite's `main` with SymbolicAWEModels2:

| V3Kite `main` | With SymbolicAWEModels2 |
| --- | --- |
| `load_sys_struct_from_yaml` | `load_authoring`, then `SymbolicAWEModel(set, definition; transforms, vsm_set, aero)` |
| `sys.segments[name].l0 = x` | `set_run_value!(sam, :segments, name, :rest_length, x)` |
| `sys.points[i].pos_w`, `sys.wings[1].elevation` | `run_value(sam, :points, name, :pos_w)`, `run_value(sam, :wings, name, :elevation)` |
| `reposition!`, then restart the integrator | `reposition!(sam)`, acts at once |
| `init_winch_torque!`, `force_to_torque` | `calc_steady_torque(sam)` |
| Serialized model files, `remake_model`, choice of backend, `analytic_jacobian` | none of these exist; the model is built anew by each `init!` |
| `sam.am` holds the wind field | the package makes its own `AtmosphericModel`, only if turbulence is on |

Benefits: the documentation of SymbolicAWEModels2 reports the V3 kite 1.8 to 2.2 times
faster at equal error, and there is no model cache to manage.

Limits that this package inherits:

- **No beam wings.** Tubes and points on a body are errors. This costs nothing here,
  because beam wings are out of scope.
- **No `AeroDirect`, `AeroPressure` or `RIGID_DYNAMICS`.**
- **No `fix_sphere`** for points, which V3Kite's settling offers as an option.
- **`body_frame_damping`** can change during a run only for points that had a value at
  `init!`; zero is enough. The loader must set it before `init!`.
- **Julia 1.13 or 1.14.** V3Kite supports 1.12 and 1.13.
- **KiteUtils 0.14.2 or later**, while V3Kite's `main` allows only 0.13, so the two
  packages cannot share an environment until pull request 87 is merged. KitePodModels 0.4.3, AtmosphericModels 0.3.14 and
  WinchControllers 0.6.6 already allow KiteUtils 0.14.

## What ties V3Kite to the V3

| V3Kite today | Where | SingleLineKites |
| --- | --- | --- |
| Tape base lengths and gains are constants | `calibration.jl` | `actuation:` block in the kite file |
| Tapes found by fixed names, else segments 87–89 | `calibration.jl` | `components:` block |
| The KCU is `points[1]` | `sim_helpers.jl`, `stabilization.jl` | `components.kcu` |
| Mid-span chord is points 10–13 | `sim_helpers.jl` | the middle stations of the wing |
| Tip and trailing-edge corrections by segment index | `V3GeomAdjustConfig` | dropped; correct the geometry file instead |
| Extra damping on points 37:38 | `set_v3_body_damping!` | dropped |
| Settling schedule hard-coded in `init` | `interface.jl` | read from `settle_settings:` |
| Cache directory uses V3Kite's UUID as a literal | `stabilization.jl` | derived from the package's own UUID |

The fixed indices are already wrong for V3Kite's own beam geometry, where the first point
is `wing_le_10` and not the KCU. There, a configured `kcu_mass` would land on the wing
tip, and the bridle angles and wing incidence that `log_state!` records come from the
wrong points. This deserves a separate fix in V3Kite.

## Kite description

The project file (`system.yaml`) keeps its layout. The kite file gains two blocks. For
the V3, whose geometry numbers its parts:

```yaml
kite_settings:
  name: v3
  components:            # name or index in the structural geometry
    kcu: 1               # point
    steering_left: 89    # segment
    steering_right: 87   # segment
    depower: 88          # segment, or null for a kite without a depower tape
  actuation:
    steering_l0: 1.6     # [m] neutral steering tape length
    steering_gain: 1.4   # [m] change per side at |rel_steering| = 1
    depower_l0: 0.2      # [m] depower tape length at rel_depower = 0
    depower_gain: 5.0    # [m] added at rel_depower = 1
```

- `components` and `actuation` have no defaults. A missing entry is an error that names
  the file and the key, so no kite silently inherits V3 values.
- Loading checks that there is exactly one winch with one tether, that every component
  exists, and that the tether starts at the KCU.
- For a kite without a depower tape, a nonzero `rel_depower` is an error.
- The keys for the backend, wing type, aero mode, beam damping and model cache go.

## Public interface

- `SingleLineKite <: AbstractKiteModel` replaces `V3KITE`; `KiteConfig` and
  `SettleConfig` replace `V3KiteConfig` and `V3SettleConfig`.
- `init(v_wind_gnd, l_tether; system_yaml, ...)`: `system_yaml` becomes required;
  `aero_mode`, `gc` and `remake_model` go.
- `step!` and `warmup!` keep their signatures.
- The state queries stay: `pos_kite`, `winch_force`, `lift_drag`, `calc_heading`,
  `drum_params` and the others. Code that reaches into `s.sys` must change.

## What is copied

| V3Kite file | Lines | Action |
| --- | ---: | --- |
| `interface.jl` | 783 | keep; read the state with `run_value` |
| `stabilization.jl` | 1055 | rewrite the settling loop; drop `relax_bridle!` and the model cache |
| `simulation.jl` | 333 | rewrite as the model loader |
| `v3_settings.jl` | 556 | keep project loading; drop replay and heading settings |
| `sim_helpers.jl` | 881 | port logging, lift and drag; drop replay and twist helpers |
| `calibration.jl` | 281 | shrink to setting and reading the tapes |
| `model_setup.jl` | 266 | port the bridle damping; drop the V3 corrections |
| `coordinate_utils.jl` | 136 | keep the angle functions; the wing frame comes from the model |
| `precompile.jl` | 68 | keep, with the two-plate kite |
| `flight_data.jl` | 471 | drop; `reposition!` places the kite for settling |
| `surfplan_adapter/` | 1314 | drop, except setting the bridle material |
| `turbulence_config.jl` | 169 | drop; `init(use_turbulence = ...)` remains |
| `photogrammetry.jl`, `ripple_metrics.jl` | 422 | drop |
| `turn_rate_id.jl`, `delay_lag_fit.jl` | 525 | drop; stays in V3Kite, see "Decided" |
| `ext/V3KiteMakieExt.jl` | 2348 | drop; one plot script in `examples/` |

Dependencies that go: SymbolicAWEModels, CSV, DataFrames, HDF5, LaTeXStrings,
Serialization, UnPack, DiscretePIDs, ModelingToolkit, ModelingToolkitBase,
SymbolicIndexingInterface and the GLMakie extension.

SymbolicAWEModels2 and its sub-package AWESolvers are not in the General registry. Until
they are, `Project.toml` needs `[sources]` entries, and SingleLineKites cannot be
registered there either.

## Data

```
data/
  2plate/   small test kite, from SymbolicAWEModels2.jl/test/data/2plate_kite
  v3/       particle geometry, CFD aero geometry and polars, settings
```

Both kites already run in SymbolicAWEModels2: the two-plate kite in an example that
steers it with its line lengths, the V3 in tests and benchmarks. The V3 has not been
steered there.

The two-plate kite is the test of generality. It names its parts differently
(`kcu_steering_left`) and has no depower tape. A kite may also live in any directory
outside the package.

## Settling

The procedure stays: hold the winch, start with high damping and let it decay, ramp the
depower tape, and turn the kite back to its target elevation and heading after each step.
In SymbolicAWEModels2, damping, tape lengths and `reposition!` all act on the running
model, so the restarts of the integrator within the loop go.

The settled state is saved as a one-row `Float64` log. A later run loads it with
`init!`, `update_from_sysstate!`.

V3Kite names this file after about 20 encoded parameters and the base names of the
project and geometry files. Two kites in different directories that both use
`system.yaml` and `struc_geometry.yaml` can therefore load each other's state. The new
name is `<kite name>_<hash>`. The hash covers the content of the geometry, polar and VSM
files, the kite and settle settings, the flight condition, and the version of
SymbolicAWEModels2.

## Comparison with V3Kite

The two packages use different solvers, so results cannot be identical. For the V3
without steering, SymbolicAWEModels2 reports positions within 5.7e-6 m of
SymbolicAWEModels after 1 s at a tolerance of 1e-8.

1. **Same start.** Settle `system_psm.yaml` in V3Kite and save the state. Fly 5 s from it
   in both packages, with constant wind, the winch braked, a steering step and a depower
   step, `vsm_interval = 1` and tight solver tolerances. Proposed limits: 1 cm in
   position, 1 % in winch force.
2. **Own settling.** Settle in each package and compare elevation, heading, winch force
   and lift-to-drag ratio of the parked kite. Set the limits after seeing the first
   results.

Use V3Kite at pull request 87 for the reference, not `main`: the changes in
SymbolicAWEModels after 0.20.0 move the settled kite by about 7 cm, and the sign of the
azimuth differs. The reference results are stored as small Arrow files, with the package
versions used.

## Steps

Each step is one pull request and ends with its check passing.

1. **Create the repository.** Copy the V3Kite files that are kept in one commit that
   cites the copied commit; its 142 MB of history is not carried over. Use a new UUID, version
   0.1.0, Julia 1.13 and 1.14. Keep MPL-2.0, the authors and the copyright headers. Copy
   `bin/` and CI without the V3Kite-specific parts.
   *Check:* the environment resolves with SymbolicAWEModels2 in a fresh clone and in CI.
2. **Record the reference** in V3Kite, as described above.
   *Check:* the V3Kite state loads in SymbolicAWEModels2 with `update_from_sysstate!`.
   If it is refused, set the positions and velocities of the points instead.
3. **Load and step the two-plate kite.** Kite file, component checks, tapes, `step!`,
   state queries, logging.
   *Check:* from the initial position, left and right steering turn it in opposite
   directions. Without a controller this kite soon turns and dives, so fly only a few
   seconds.
4. **Load and step the V3.**
   *Check:* comparison 1. Only data files are added, no code for the V3.
5. **Settle.** Settling loop, saved state, `init`, `warmup!`, turbulence.
   *Check:* comparison 2; both kites settle; a second `init` loads the saved state.
6. **Document and release.** README with a section "Add your own kite", two examples
   (parking, steering step), changelog.
   *Check:* the README steps work in a fresh clone, and no `V3`, `v3` or literal point or
   segment index remains in `src/`.

## Tests

- **Fast:** settings and their error messages, tape conversion round trips, component
  lookup by name and by index, names of saved states (same file names in two directories
  must differ).
- **Two-plate kite:** step, settle, state queries. Runs in CI on every pull request.
- **V3 comparison:** slower; runs in CI on `main` and on request.

## Risks

- **Settling may need new tuning.** The schedule and the damping floor
  (`MIN_SETTLE_DAMPING_PER_STIFFNESS = 0.0015`) were tuned on the V3 with another solver.
  Both become settings of the kite. The two-plate kite has never been settled this way.
- **SymbolicAWEModels2 is at an early stage.** Its API may change. Pin a commit, and keep
  all calls to it in one or two files.
- **Two copies diverge.** Fixes to code shared with V3Kite must be made twice, see
  "Decided".

## Decided

- SingleLineKites has no beam wings and no flight replay. V3Kite keeps both, stays on
  SymbolicAWEModels, and remains a separate package.
- The turn-rate identification (`turn_rate_id.jl`, `delay_lag_fit.jl`) stays in V3Kite for
  now. The controller packages use it from there. Until V3Kite's pull request 87 is
  merged, V3Kite and SingleLineKites cannot share an environment: scripts that use both
  need two environments and exchange log files.

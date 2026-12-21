# CLIO agent + ALCF Inkling runs Microcircuit_Small on a Vista compute node

**Date:** 2026-12-19 · **Job:** Slurm 1249975 (`gg`, node `i614-041`, 16 slots) · **Allocation:** IBN22011
**Driver:** `vista/bin/clio-agent-miv-inkling.slurm`

Question: can the CLIO agent, with a model served by the ALCF inference
endpoints, run the smallest MiV simulation by itself on a compute node and
duplicate an earlier result?

**Answer: yes for the earlier Vista run (bit-identical), not comparable to the
2022 reference file.** The run writes no spike events because the stimulus is
never loaded ([cause below](#why-there-are-no-spike-events-2026-121920)).

## Setup

| Item | Value |
|---|---|
| Agent | `clio-agent` `develop` `2016ac4ef` (`/work/11623/hyoklee/clio-agent/.venv`), `clio-agent serve` on the compute node, one headless `--query` turn |
| Model | `argonne_tara/inkling-bf16` (ALCF `tara` cluster; ALCF also serves `inkling-2-small` on `tara` and `minerva`) |
| Auth | ALCF Globus sign-in, `CLIO_SECRET_STORE=file`; the compute node reaches `inference-api.alcf.anl.gov` directly |
| Simulation | Microcircuit_Small, 187 cells (see [concept: MiV Microcircuit](concept-miv-microcircuit.md)); 16 ranks, `--tstop 200 --dt 0.025`, native parallel HDF5 |
| Inputs | [MiV_Cells_Microcircuit_Small_20220410.h5](source-MiV_Cells_Microcircuit_Small_20220410_h5.md), [MiV_Connections_Microcircuit_Small_20220410.h5](source-MiV_Connections_Microcircuit_Small_20220410_h5.md) (Globus copies in `globus_dl/`) |
| Config | case 7 `config/` (no gap junctions) + case 6 `templates/` and `mechanisms/`, the same combination as `vista/bin/gpu_globus/run_miv_globus_gpu.slurm` |
| References | Vista native run 1090324 (2026-10-22, same command) and [Microcircuit_Small_results_20220928_1620.h5](source-Microcircuit_Small_results_20220928_1620_h5.md) |

The job script only stages a workspace (`$SCRATCH/clio-test/miv-ws-<jobid>`:
inputs, the two reference files, and a `TASK.md`). `TASK.md` gives the agent
the environment script and the exact `mpirun … run-network` command, so this
measures **execution and faithful reporting**, not whether the agent can derive
the recipe. After the agent's turn the job re-checks the output itself
(`h5diff` + h5py), independent of what the agent claims.

## Result

| Check | Outcome |
|---|---|
| Agent turn | `status: completed`, 549 s, 1 turn, 706,159 input / 5,494 output tokens |
| Simulation | rc 0; created cells 1.32 s, connected cells 14.34 s, ran simulation 15.92 s (run 1090324: 0.38 / 11.21 / 15.70 s) |
| `h5diff` agent output vs Vista native 1090324 | **identical** (agent's verdict and the job's own check agree) |
| Output size | 1,261,778 bytes, same as the reference |
| Spike events, agent run and run 1090324 | **no `Spike Events` group, no STIM population**; only `Intracellular soma` traces for PYR/PVBC/OLM |
| Spike events, 2022 reference (750 ms) | STIM 662, PYR 45, PVBC 4,202, OLM 217 |

The agent sourced the environment, ran the simulation, ran `h5diff` (and again
with `-v`), inspected all three files with h5py, and wrote `REPORT.md`. When the
requested spike dataset turned out not to exist in its own output it reported
"dataset not present" instead of inventing counts.

Two earlier Vista native runs (1089149 and 1090324) are also `h5diff`-identical
to each other, so the 16-rank result is deterministic on this stack.

## Caveats

- **Token cost:** 706k input tokens for a five-step task (the agent's context is
  resent on each tool step).
- **The bit-identical check is weaker than it looks:** with no spikes written,
  it compares voltage traces and LFP only.
- **Missing spike events:** investigated below. The network gets no stimulus.

## Why there are no spike events (2026-12-19/20)

**The STIM spike trains are never loaded, so the network receives no input and
no cell reaches threshold.** It is a namespace mismatch, not a short `tstop`.

| Evidence | Value |
|---|---|
| Config (`Microcircuit_Small.yaml`, STIM `spike train`) | `namespace: Input Spikes` |
| Dataset (`MiV_Cells_Microcircuit_Small_20220410.h5`, STIM) | namespace **`Input Spikes A Diag`** (10 cells, 5,902 spikes, −249 … 28,783 ms) |
| Installed `miv_simulator` `network.py:1308` | uses the config namespace verbatim; `--arena-id=A --stimulus-id=Diag` no longer affect it |
| MiV-Simulator commit `75110f3` (2025-05-13, "more fixes in spike encoder branch") | removed `f"{namespace} {env.arena_id} {env.stimulus_id}"` from `init_input_cells` |
| Run log | 0 lines of `Initializing stimulus population STIM` (`has_vecstim` stays False, no warning) |
| Peak soma voltage in the run | PYR −58.0, PVBC −65.0, OLM −66.0 mV (2022 reference: +25.7, +52.2, +18.8 mV) |
| Spikes in the run | 0 for every population, STIM included; `spikeout` then appends an empty dict, so no `Spike Events` group and no `STIM` group is created |

`tstop` does not explain it. `run()` stops at absolute `h.tstop = env.tstop`, and
absolute time includes the 250 ms equilibration, so `--tstop 200` covers trial
time −250 … −50 ms. In that same window the 2022 file already has spikes:

| Population | 2022 file, all | 2022 file, t in [−250, −50) | Vista tstop=200 run |
|---|---|---|---|
| STIM | 662 | 175 | 0 |
| PYR | 45 | 23 | 0 |
| PVBC | 4,202 | 1,099 | 0 |
| OLM | 217 | 90 | 0 |

Consequences:

- Every Vista run of this recipe (jobs 1088353–1090324 and 1249975) simulated an
  **unstimulated** network. Their `h5diff` agreement is real but only shows that
  resting voltage traces and LFP are deterministic.
- The 2022 file holds **two appended runs** (STIM and PVBC have 2 entries per
  gid; `Trial Duration` values 750 and 1000), so its totals are not the counts
  of one 750 ms run.
- The ares case-7 note that "`tstop=200` ends before the first STIM spike" is a
  separate effect on a different input file.

**Fix to test (not yet run):** set `namespace: Input Spikes A Diag` in a copy of
the config, or restore the arena/stimulus suffix in `init_input_cells`.
`vista/bin/miv_small_spikes.slurm` does the config variant at tstop 200 and 750
and compares spikes per gid with the 2022 file via `vista/bin/miv_spike_check.py`.
It could not be submitted on 2026-12-20: login1 caps a user at 100 processes
and the interactive session held 99, so the `sbatch` wrapper could not fork.

## Reproduce

```bash
cd $SCRATCH/clio-test
sbatch /work/11623/hyoklee/vista/bin/clio-agent-miv-inkling.slurm
# other model: MODEL=argonne_minerva/inkling-2-small sbatch …
```

Output: `$SCRATCH/clio-test/miv-inkling-<jobid>.out` (agent answer, independent
check, the agent's `REPORT.md`), `miv-inkling-<jobid>.json` (raw turn).

# CLIO agent + ALCF Inkling runs Microcircuit_Small on a Vista compute node

**Date:** 2026-12-19 · **Job:** Slurm 1249975 (`gg`, node `i614-041`, 16 slots) · **Allocation:** IBN22011
**Driver:** `vista/bin/clio-agent-miv-inkling.slurm`

Question: can the CLIO agent, with a model served by the ALCF inference
endpoints, run the smallest MiV simulation by itself on a compute node and
duplicate an earlier result?

**Answer: yes for the earlier Vista run (bit-identical), not comparable to the
2022 reference file.** The run writes no spike events because the stimulus is
never loaded ([cause below](#why-there-are-no-spike-events-2026-121920)).
Correcting the namespace brings the spikes back, but the 2022 file used a
different stimulus
([job 1254817](#confirmation-run-with-the-corrected-namespace-job-1254817-2026-12-20)).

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
- The 2022 file has 2 entries per gid for STIM and PVBC and `Trial Duration`
  values 750 and 1000. This was first read as two appended runs. Job 1254817
  shows one run writes one entry per segment, so it is more likely **one run
  written in two segments** (the pattern matches `--tstop 500`: writes at 500
  and 750 ms absolute, last spike at trial time 500 ms). The code trace agrees:
  `--tstop 500` gives `Trial Duration` 750 for the first segment and 1000 for
  the second ([trace](#where-the-trial-metadata-goes-wrong-traced-2026-12-22)).
- The ares case-7 note that "`tstop=200` ends before the first STIM spike" is a
  separate effect on a different input file.

## Confirmation run with the corrected namespace (job 1254817, 2026-12-20)

`vista/bin/miv_small_spikes.slurm` re-ran the same command on a `gg` node with a
config copy whose STIM namespace is `Input Spikes A Diag`
(`TSTOPS="200 1000 1250"`), then compared spikes with
`vista/bin/miv_spike_check.py`. **The fix restores the stimulus and the network
spikes. It does not reproduce the 2022 file.**

| Run | STIM | PYR | PVBC | OLM | Peak soma v PYR / PVBC / OLM (mV) | Simulation time |
|---|---|---|---|---|---|---|
| unfixed, `--tstop 200` (agent run) | 0 | 0 | 0 | 0 | −58.0 / −65.0 / −66.0 | 15.9 s |
| fixed, `--tstop 200` | 43 | 41 | 411 | 230 | 35.6 / 52.4 / 18.1 | 15.1 s |
| fixed, `--tstop 1000` | 262 | 246 | 2,391 | 1,461 | 37.1 / 53.3 / 18.9 | 97.6 s |
| fixed, `--tstop 1250` | 310 | 312 | 2,893 | 1,762 | 38.1 / 53.3 / 18.9 | 116.8 s |
| 2022 reference | 662 | 45 | 4,202 | 217 | 25.7 / 52.2 / 18.8 | n/a |

Each fixed run logs one `Initializing stimulus population STIM` line and
`Spike train for STIM gid 0 is of length 220 (28.0 : 9633.0 ms)`.

Same trial-time windows, fixed run against the 2022 file:

| Population | 2022, [−250, −50) | fixed, [−250, −50) | 2022, [−250, 500) | fixed `--tstop 1000`, [−250, 500) |
|---|---|---|---|---|
| STIM | 175 | 43 | 660 | 161 |
| PYR | 23 | 41 | 45 | 168 |
| PVBC | 1,099 | 411 | 4,202 | 1,559 |
| OLM | 90 | 230 | 217 | 860 |

- **The 2022 file was driven by a different stimulus.** STIM cells only replay
  their input trains, so the same input would give the same STIM spikes. The
  2022 file has about 4× as many STIM spikes in both windows, and only 15 of its
  662 STIM spikes fall within 0.05 ms of a spike in the fixed `--tstop 1000`
  run. No per-gid train is identical in any population.
- **The cells file therefore cannot reproduce the 2022 result**, whatever the
  code version: its only STIM namespace is `Input Spikes A Diag`.
- **`--tstop` is not handled uniformly.** `--tstop 200` stopped at 200 ms
  absolute (trial time −50 ms). `--tstop 1000` and `1250` ran to 1250 and
  1500 ms absolute, written in three segments (500, 1000, end), which gives
  3 entries per STIM gid and `Trial Duration` values 1250/1500 and 1500/1750.
  Cause: `env.tstop` is overwritten after the first write segment
  ([trace below](#where-the-trial-metadata-goes-wrong-traced-2026-12-22)).
- **Recorded STIM spikes equal the input trains, gid by gid** (checked
  2026-12-21 with `vista/bin/miv_stim_gid_check.py <workspace> 1254817`,
  workspace `$SCRATCH/clio-test/miv-ws-1249975`). All 10 gids match the input
  spikes before the end time: 43 of 43 (t < −50 ms) at `--tstop 200`, 262 of 262
  (t < 1000 ms) at `--tstop 1000`, 310 of 310 (t < 1250 ms) at `--tstop 1250`.
- **The write segments do not overlap.** Recorded and unique spike counts are
  equal in every run, so nothing is double-counted.
- **A time shift does not explain the 2022 mismatch.** Of the 662 unique STIM
  spikes in the 2022 file, 15 appear in the input trains at offset 0, 14 at
  +250 ms and 11 at −250 ms.
- **The 614 vs 220 spike counts for gid 0 are consistent** (resolved
  2026-12-21). The cells file stores three trials per gid (`Trial Index` 0, 1,
  2; `Trial Duration` 9678 ms each); for gid 0 they hold 220, 200 and 194
  spikes, 614 in total. `run-network` defaults to `n_trials=1`, so
  `merge_spiketrain_trials` keeps only trial 0: 220 spikes from −222 to
  9,383 ms. `init_input_cells` then adds the 250 ms `Equilibration Duration`
  (`Input_Configuration.yaml`), which gives the logged 28.0 to 9,633.0 ms.

- **`n_trials` above 1 misplaces later trials**: found by calling
  `merge_spiketrain_trials` on the stored trains, then confirmed end to end
  ([job 1256532](#two-trial-run-job-1256532-2026-12-21)).

## Two-trial run (job 1256532, 2026-12-21)

`vista/bin/miv_small_ntrials.slurm` ran the corrected-namespace config with
`n_trials=2` and `--tstop 9678` (the stored trial duration) on a `gg` node,
16 ranks: 19,856 ms simulated in 1,509.9 s, job elapsed 34 min 24 s.
`run-network` has **no `--n-trials` option**, so `vista/bin/miv_run_ntrials.py`
wraps it and passes `n_trials` to `Env`. A plain `run-network` call therefore
always uses one trial and cannot reach this bug.

**The second trial's stimulus arrives one trial duration late.** Checked with
`vista/bin/miv_ntrials_check.py <workspace> <results dir> 9678`:

| Check | Result |
|---|---|
| Log line for gid 0 | train of length 420 (28.0 to 29,006.0 ms); stored trial 1 ends at 19,078 ms |
| STIM spikes recorded | 2,071 |
| Predicted if trial 1 is shifted by a further 9,678 ms | 2,071; all 10 gids match spike for spike |
| Predicted if stored times are kept | 3,958; no gid matches |
| STIM population silent | 9,678 to 19,359 ms absolute (gid 0: 9,633 to 19,371 ms) |

The network follows the stimulus, so it is nearly silent for half the run:

| Population | Total | Before 9,678 ms | 9,678 to 19,359 ms | From 19,359 ms |
|---|---|---|---|---|
| PYR | 2,161 | 2,069 | 4 | 88 |
| PVBC | 19,930 | 18,977 | 71 | 882 |
| OLM | 11,076 | 10,470 | 72 | 534 |

- **Cause:** the cells file stores trials 1 and 2 at absolute times, and
  `merge_spiketrain_trials` adds `sum(trial_duration[:i])` again.
- **The output's trial metadata is also inconsistent across write segments.**
  The first 500 ms segment is split at 250 ms into trials 0 and 1 with
  `Trial Duration` 9928. Every later segment labels all spikes trial 1 with
  `Trial Duration` 20106 (the whole run plus equilibration), so stored times
  run from about −19,800 to −550 ms. Absolute time has to be rebuilt per
  segment as `t + 250 + sum(Trial Duration[:trial])`; that reconstruction is
  what gives the exact match above.

### Where the trial metadata goes wrong (traced 2026-12-22)

Read from the installed `miv_simulator` (`network.py` `run`, `utils/io.py`
`spikeout` and `recsout`, `utils/utils.py` `get_trial_time_ranges`); every
prediction below matches the files from jobs 1254817 and 1256532. There are
two independent defects, both in how each write segment is labelled.

1. **`env.tstop` changes meaning after the first segment.** `run` computes the
   total `tstop = (env.tstop + equilibration) * n_trials` and builds the
   checkpoint segments from it. At the end of every loop pass it executes
   `env.tstop = env.simtime.tstop`, and `simtime.tstop` is that total. So
   `env.tstop` is the per-trial `--tstop` during the first segment and the whole
   run length afterwards. `spikeout` and `recsout` write
   `Trial Duration = env.tstop + equilibration`, which gives:

   | Run | First segment | Later segments |
   |---|---|---|
   | `--tstop 1000`, 1 trial | 1250 | 1500 |
   | `--tstop 1250`, 1 trial | 1500 | 1750 |
   | `--tstop 9678`, 2 trials | 9928 | 20106 |
   | `--tstop 500`, 1 trial (2022 file pattern) | 750 | 1000 |

2. **Trial boundaries come from the time recorded so far, not from the trial
   length.** `spikeout` calls `get_trial_time_ranges(env.t_rec, n_trials)`,
   which cuts the span of `t_rec` into `n_trials` equal parts. `t_rec` holds
   0 to the current time (it is only cleared with `--checkpoint-clear-data`).
   In the first segment the span is 0 to 500 ms, so the boundary is 250 ms.
   In segment k the boundary is at half the current time, which is always
   before that segment's spikes, so they are all labelled trial 1. The true
   boundary, 9,928 ms, is never used. With `--checkpoint-clear-data` each
   segment would instead be cut in half.

The same overwrite explains the `--tstop` behaviour above. The loop runs each
segment to `min(segment end, env.tstop)`. For `--tstop 200` the only segment
ends at 450 ms, above `env.tstop` = 200, so the run stops at 200 ms and never
simulates the last 250 ms. For `--tstop 1000` the first segment (500 ms) is
below 1000, and `env.tstop` is then raised to 1250, so the run completes. A
run is cut short by the equilibration duration whenever `--tstop` is at most
250 ms; from 251 to 500 ms the overwrite happens in time and it completes.

With one trial the stored spike times are still correct: the time shift only
uses the durations of preceding trials, and there are none. Only the
`Trial Duration` attribute is wrong (too large by 250 ms after the first
segment). With more than one trial both the labels and the times are wrong.

Reported upstream on 2026-12-23 as
[GazzolaLab/MiV-Simulator#108](https://github.com/GazzolaLab/MiV-Simulator/issues/108),
together with the `merge_spiketrain_trials` double offset. All three defects
are still in upstream `main` (`ac7cad8`).

## Reproduce

```bash
cd $SCRATCH/clio-test
sbatch /work/11623/hyoklee/vista/bin/clio-agent-miv-inkling.slurm
# other model: MODEL=argonne_minerva/inkling-2-small sbatch …
```

Output: `$SCRATCH/clio-test/miv-inkling-<jobid>.out` (agent answer, independent
check, the agent's `REPORT.md`), `miv-inkling-<jobid>.json` (raw turn).

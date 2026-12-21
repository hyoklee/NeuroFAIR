# CLIO agent + ALCF Inkling runs Microcircuit_Small on a Vista compute node

**Date:** 2026-12-19 · **Job:** Slurm 1249975 (`gg`, node `i614-041`, 16 slots) · **Allocation:** IBN22011
**Driver:** `vista/bin/clio-agent-miv-inkling.slurm`

Question: can the CLIO agent, with a model served by the ALCF inference
endpoints, run the smallest MiV simulation by itself on a compute node and
duplicate an earlier result?

**Answer: yes for the earlier Vista run (bit-identical), not comparable to the
2022 reference file** (this 200 ms run writes no spike events; see below).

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
- **Missing spike events:** an earlier ares finding
  ([miv_iowarp_ares_case7_1020.md](miv_iowarp_ares_case7_1020.md)) is that
  `tstop=200` ends before the first STIM spike (256–407 ms). Follow-up
  investigation is recorded in the section below once done.

## Reproduce

```bash
cd $SCRATCH/clio-test
sbatch /work/11623/hyoklee/vista/bin/clio-agent-miv-inkling.slurm
# other model: MODEL=argonne_minerva/inkling-2-small sbatch …
```

Output: `$SCRATCH/clio-test/miv-inkling-<jobid>.out` (agent answer, independent
check, the agent's `REPORT.md`), `miv-inkling-<jobid>.json` (raw turn).

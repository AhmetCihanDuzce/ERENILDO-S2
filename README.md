# Supplementary S2, v18: Results, records and supporting material

For **Reducing MILP Calls in Exact Pareto Enumeration through Lexicographic Objective Aggregation**,
Axioms manuscript 4723891.

This is the integrated release: it preserves v16 and includes all three formerly separate verification
and diagnostics archives. Start with [INTEGRATED_EVIDENCE_GUIDE.md](INTEGRATED_EVIDENCE_GUIDE.md).
The other half of this release is [Supplementary S1](../Supplementary_S1/README.md).

From the sibling `Supplementary_S1` directory:

```bash
python -m pip install -r requirements_v18.txt
python reproduce_all.py all --results ../Supplementary_S2 --out ../../axioms_v18_reproduction
```

All three intact evidence archives are in S2 at `additional_evidence/archives/`; their complete Python
sources are also in S1 at `evidence_code/`. No separate diagnostics package is needed.
The original experiments and results are preserved. This command verifies/reconstructs existing
results without running optimization. The output directory must be new and outside S1 and S2.

See `provenance/table_reproduction_map.csv` for coverage and `provenance/integrated_evidence.json`
for source identities. The original Notes 1-7 and historical instructions follow unchanged in scope.

---

## Original study instructions, retained for context

# Supplementary S2 Results and supporting material

Supporting material for *Reducing MILP Calls in Exact Pareto Enumeration through Lexicographic Objective Aggregation*.

Start with **Supplementary_S2_Notes.pdf** or its Word copy. Reproduction code is in [Supplementary S1](../Supplementary_S1/README.md). Note 7 summarizes the supplementary timing results. Notes 1–6 describe the original studies.

## Reading the method fields

**Sequential** and **Final-two-stage aggregation** are the two manuscript configurations. Where space is limited, tables use **Aggregation** for the latter. Original records and CSV column names retain `Standard`, `standard` or `seq` for the first configuration and `EREN-ILDO`, `block2` or `pair` for the second. A paired elapsed-time ratio divides the aggregation time by the sequential time at the same worker count. A ratio below one favors aggregation.

## Primary records

| Cohort | Inputs | Runs | Completed | Time limited |
| --- | ---: | ---: | ---: | ---: |
| Main panel | 85 | 510 | 510 | 0 |
| Independent-reference twelve-city TSP | 1 | 6 | 2 | 4 |
| Fixed-budget inputs | 10 | 60 | 15 | 45 |
| Larger inputs | 6 | 36 | 6 | 30 |
| Total | 102 | 612 | 533 | 79 |

The methods use matching budgets within each method–worker pair. A time-limited point count records accepted nondominated images found by the common deadline. It does not claim complete-front enumeration. Oracle-stage optimality and completion of the whole enumeration are separate properties. Sensitivity repeats, archived errors, and software tests remain outside the 612 primary rows.

The 85 main-panel reference sets are supplied with the benchmark evidence. The extra TSP3-12-1 reference was generated independently by exhaustive C++ enumeration for this study, with 403 nondominated images. Complete independent reference fronts are not supplied for the fixed-budget and larger-input cohorts. Their checks include feasible binary witnesses, objective values, observed-set nondominance, and matching solution sets in completed method pairs.

## Contents

| Location | Contents |
| --- | --- |
| `Supplementary_S2_Notes.pdf` and `.docx` | Supporting notes and supplementary timing summary |
| `tables/primary_runs.csv` | Unified index of 612 primary runs, status, counts, times, counters, hashes, and terminal paths |
| `tables/input_registry.csv` | JSON inputs and their immutable identities; original KP/AP text inputs are in the archived benchmark folders |
| `tables/01_...csv` through `09_...csv` | Primary analysis and sensitivity tables. Cohorts are identified by series, and Table 01 includes the within-pair matching flag. Table 02 gives a brief interpretation of each ratio. |
| `tables/11_FIXED_BUDGET_PAIRS.csv` | Readable method-paired view of the 60 fixed-budget records |
| `tables/12_LARGER_INPUT_PAIRS.csv` | Readable method-paired view of the 36 larger-input records |
| `tables/fixed_budget_*.csv` | Fixed-budget checkpoints, summaries, and separate repeat index |
| `records/main_panel/` | Original main-panel supporting data, audits, and repeat evidence |
| `records/fixed_budget/` | Fixed-budget inputs, terminals, journals, and checkpoints |
| `records/larger_inputs/` | Expanded larger-input archives, grouped by cohort |
| `archive_code_data/` | Data and metadata from the original code distribution; paired with S1 archived code for reconstruction |
| `figures/regenerated_analysis/` | Plots from the archived analysis, with the series names used in the source data |
| `figures/manuscript/` | Final manuscript PNGs for Figures 1, 2 and 3, plus PDFs for Figures 1 and 3 |
| `reproducibility_inputs/` | Eight original ZIP inputs for the additional analyses. The six other inputs are in the timing archive directories. All 14 relative paths and hashes are in the reproducibility supplement. |
| `provenance/` | Source-to-publication mapping, source-manifest checks, software tests, primary audit, and original package metadata |

`time_s` in the unified table is a completion time for completed runs and an observation duration otherwise. Raw terminal and method labels remain separately recorded. Shutdown can add a small overhead to the nominal cap. Checkpoint tables report the scheduled budget observations. The four time-limited TSP3-12-1 terminals store their vectors in final journals, identified by `point_vectors_record_path`.

## Verification and reproduction

Place this directory beside `Supplementary_S1`, then follow the S1 README:

```bash
cd ../Supplementary_S1
python reproduce.py verify --results ../Supplementary_S2 --out ../../verification_output
python reproduce.py analyze --results ../Supplementary_S2 --out ../../analysis_output
```

Verification checks the complete file manifests and source-byte identities, all 612 selected terminal records, 516 reference-set comparisons, 265 completed method pairs, and 41,614 binary witnesses. Analysis checks the nine frozen CSVs in the staged snapshot. Exact fields and floating-point tolerances are documented in S1. The report records byte-level agreement separately. In the tables, V10, V27 and V28 identify archived measurement series. Each frozen expected table is available in the staged snapshot. Both commands analyze recorded results.

Large text records use **lossless gzip** so that individual repository files remain manageable. Read `.json.gz` with Python `gzip.open(path, 'rt')`; JSON Lines files use one JSON record per line. `provenance/source_file_index.csv` records source-file checksums, compression, and distribution paths. `MANIFEST_SHA256.json` covers distributed files. Terminal, checkpoint, and journal records retain their recorded values. The source verification reports document checks on the historical source distributions.

Source code and software tests are in S1. Software-validation outputs are in `provenance/publication_software_validation/`. Commands and diagnostic traces in its reader copy use paths relative to the validation directory. The historical ZIPs in `reproducibility_inputs/` preserve their original contents and checksums. Use the top-level S1 and S2 documentation for the published edition.

AP p=4, n=30 is a synthetic derived input formed by adding a generated fourth objective to the official three-objective input. Its seed and generation metadata are preserved with the cohort. Third-party full-text articles are not redistributed.

## Supplementary repeated timing

We used ten repetitions for 40 short-running instances, five for 32 intermediate-duration instances, and three for 13 long-running instances. The series contains **3,594 runs** and **1,797 method comparisons** across 85 instances.

The median aggregation-to-sequential time ratio was below one in **240 of 255** instance–worker combinations. In **115**, each method was faster in at least one repetition.

| File | Contents |
| --- | --- |
| `revision_timing/timing_cells.csv` | Median elapsed times, observed ranges and time ratios |
| `revision_timing/coverage.csv` | Repetition counts by instance |
| `revision_timing/repetition_group_outcomes.csv` | Summary by repetition group and worker count |

For each instance, the two methods were repeated at all three worker levels on the same host. The timing tables report measurements and ratios. In `archive_evidence.csv`, the SHA-256 checksum identifies the exact input ZIP. The S1 verification command also outputs archive identifiers and matching diagnostics.

## TSP3-12-1 progress figure

Figure 3 shows four recorded progress trajectories from the common 2,400 s budget. `tables/tsp12_progress_checkpoints.csv` contains the 640 observations. The source journals are in `records/main_panel/evidence/journals/`, and the figure files are in `figures/manuscript/`. S1 contains the plotting script.


## Integrated release validation

The completed v18 verification report and logs are in `Supplementary_S2/provenance/v18_validation/`. The primary records, nine primary analysis CSVs, 85-instance repeated-timing series and all three integrated evidence archives were checked. No optimization runs were started.

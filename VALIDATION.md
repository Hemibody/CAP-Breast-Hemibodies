# Validation record

## Current CAP_Analysis status

This section describes the current project layout and the latest user-reported Windows result.

- The canonical repository is `CAP_Analysis/`; the external data root is configured as `CAP_DATA_ROOT`, and stages share one `CAP_RUN_ID` under `CAP_DATA_ROOT/runs/<CAP_RUN_ID>/`.
- Stage `05_three_proteome` is registered in `cap.paths` and was included in the same run as the existing stages. Notebook 005 completed successfully on the Windows `cap-rerun` environment, according to the user.
- The confirmed proteomics inputs are under `CAP_DATA_ROOT/references/proteomics/`. Stage 005 writes `tables/`, `figures/`, `run_provenance.json` and `input_checksums.json` in its stage directory.
- `.env.example` has been added. The local `.env` is not a repository input and must remain ignored; submitted documentation must not contain a machine-specific absolute data path.
- A fresh Windows installation and full end-to-end execution of the R-dependent 000–004 workflow under the new paths have not yet been confirmed. The duplicate-directory inventory and cleanup are also still pending.

### Run provenance and the status of the independent reproduction

The preprocessing and downstream stages of run `cap_preprocessing_20261120_210737` were executed on a Windows 10 workstation with Python 3.11.15 and, where applicable, R 4.6.2. Each stage wrote a `run_provenance.json` file that records the git commit, the working-tree state, notebook and input checksums, and package versions. The run records are kept unchanged as raw evidence. They contain the local repository and data paths of the workstation (`D:\IdeaProjects\...`, `D:\CAP_Data`), which are retained for transparency and are the only machine-specific paths in this record.

| Stage | Created (UTC) | Commit recorded | Working tree at run |
| --- | --- | --- | --- |
| 000 cohort | 2026-11-20 20:08 | 74d4395 | clean (R reported unavailable) |
| 001 Papermill | 2026-11-20 21:46 | 9124e1a | modified |
| 002 Celltype ID | 2026-11-21 08:20 | 9124e1a | modified |
| 003d | 2026-11-21 21:59 | 9124e1a | modified |
| 003a | 2026-11-23 09:40 | c4bec59 | modified |
| 003b | 2026-11-23 14:03 | c4bec59 | modified |
| 003c | 2026-11-23 18:10 | 38764bd | clean |
| 004 | 2026-11-24 09:41 | 8189a95 | clean |
| 005 | 2026-11-24 09:50 | 1012ae6 | modified |

Stage 001 (Papermill driver) ran on a modified working tree at `9124e1a`. Its source-hash check is described above. The per-sample preprocessing outputs and the combined QC summary of this run have not been reviewed in this document.

Stages 000, 003c and 004 ran on clean commits. The other stages ran on commits with uncommitted notebook changes. According to the repository owner, these notebook changes were committed to `master` of `CAP_Check` afterwards; `master` is 17 commits ahead of `9124e1a`. The run is recorded as based on commit `9124e1a` plus the uncommitted notebook changes. Whether the committed notebooks reproduce the exact source state of the run has **not yet been verified** against the recorded source hashes (`source_sha256`). For `001_Papermill.ipynb`, the recorded values are `source_sha256` `25627e1f…` and file hash `1b6deca6…`. Neither is reproduced by the executed notebook with outputs (`source_sha256` `d743f81f…`, file hash `6b81f903…`) or by the committed repository version, whose hashes have not yet been verified. The recorded state was a modified working tree, so the committed version is not expected to match. The executed notebooks with outputs are archived at Zenodo (https://zenodo.org/records/24504034, embargoed until 1 December 2028); the SHA256 values are listed in the record's `SHA256SUMS.csv`. The hash check for the other notebooks is pending.

The lowercase reference to `001_preprocessing.ipynb` in the path cell of `001_Papermill` was corrected to `001_Preprocessing.ipynb` in commit `d87e3a9` (24 November 2026, after the run). Windows file systems ignore letter case, which most likely explains why the run succeeded with the old name. A checkout on a case-sensitive system (Linux, macOS) would fail at this path.

**Status for submission.** No single clean run covering stages 000–005 on one committed state exists yet. Stages 002, 003a, 003b, 003d and 005 ran on modified working trees. The numerical results of stage 003b must be confirmed against a clean rerun before the manuscript states them as reproducible. Until then, this record should be read as documentation of the runs listed above, not as a reproducibility claim.

An independent reproduction from a fresh checkout of a single committed state, on a fresh installation, has **not** been performed.

# Validation record

## Frozen run

The analysis run `cap_preprocessing_20261120_210737` is frozen at the commit tagged `freeze-cap_preprocessing_20261120_210737`. Its stage records are in [run_records/](run_records/), and its limits are in [LIMITATIONS.md](LIMITATIONS.md).

- All nine stages (00 to 05, with 03a to 03d) completed in this run.
- The run was built on Windows 10 with Python 3.11.15 and R 4.6.2 (ucrt). Stage 01 used Papermill; the other stages were run interactively.
- Stage commits and dirty flags are listed in `run_records/cap_preprocessing_20261120_210737/stage_summary.csv`.

## Windows environment

- The `cap-rerun` environment was tested on Windows. The environment files in this repository, [environment.yml](environment.yml) and [environment_R.json](environment_R.json), install and the pipeline runs from them.
- Those files record the versions in the stage 01 provenance. Conda-managed packages are not pinned.
- The original environment had duplicate installs of four packages. The pins reflect the code that ran. Details are in [LIMITATIONS.md](LIMITATIONS.md).

## Open items

- A fresh-machine installation has not been separately confirmed beyond the Windows test above.
- The R-dependent workflow has not been re-run from a fresh checkout of this repository.
- The cohort release file (`config/cohort_release_2026-11-13.csv`) is not in the repository. It is needed for stage 00 and is available on request through the Zenodo record once it is published.

# Sampling representational plasticity of simple imagined movements across days enables long-term neuroprosthetic control

## What this dataset is

This is a derivative dataset containing neural features computed by the original authors and shared on DANDI (dandiset 001535, CC-BY-4.0). It does not contain raw ECoG voltage. The neural features combine high-gamma amplitude activity (70-150 Hz) and low-frequency motor cortical potentials (<25 Hz), downsampled from the original 1 kHz sampling rate to 100 Hz.

## Contents

- Subjects: `1` (`sub-BRAVO1`)
- Sessions: `0`
- NWB recordings: `1` (`sub-BRAVO1/ieeg/sub-BRAVO1_task-bci_ieeg.nwb`)
- Recording contents: `256` feature channels at `100` Hz across `9,737` trials

Each trial is its own NWB TimeSeries (`acquisition/trial_<n>`, “Neural features (features X time) for single trial”), 180–1109 samples long (median 520) at 100 Hz, with 256 feature columns in source unit `arbitrary`. Trials are not concatenated; there is no continuous recording in this dataset.

The NWB trial table (`intervals/trials`) gives, per trial, `target_id` (9 targets), `is_robot` (1886 trials), and `is_virtual` (7851 trials). Its start/stop times are marked “(DUMMY)” in the source, so no `events.tsv` with onsets is provided.

The source record states a 128-channel ECoG grid and two feature types but does not document the order of the 256 columns; `channels.tsv` therefore lists them as `feature001`–`feature256`. Electrode names, positions, amplifier, and reference are not in the source record (n/a). `electrodes.tsv` has 128 placeholder rows (`contact001`–`contact128`, coordinates n/a) because BIDS requires the file.

## Privacy and NWB screen evidence

An exhaustive `h5py` privacy and integrity verification of `sub-BRAVO1/ieeg/sub-BRAVO1_task-bci_ieeg.nwb` (4,773,567,412 bytes; SHA-256 `3f358ccb4b04d791d350a6e292d33803090639dda3cf608fc1c4130cd88b0cd0`) found that `file_create_date`, `session_start_time`, and `timestamps_reference_time` are all `1900-01-01T00:00:00.000000+00:00`. The full HDF5 scan across root metadata, `general/*`, `general/subject/*`, `intervals/trials`, and all `9,737` `acquisition/trial_*` groups found 0 calendar dates finer than `1900-01-01`, 0 local file paths, and 0 participant names or other direct identifiers.

All `9,737` trial neural feature arrays (`256` `float32` channels per trial, `180`–`1109` samples at `100` Hz, median `520`, `5,024,120` samples total = `13.955889` h, 0 NaN/Inf trials) and relative within-trial timestamps (`t0 = 0.0` s, `dt = 0.01` s) are preserved intact. The current `HEAD` tree contains 1 `.nwb` file and 0 BrainVision files. Four BrainVision runs present in earlier commits `b0cc74b`–`4da78e8` were replaced in `3445629`; `nemar dataset screen --committed` verified 8/8 historical BrainVision headers clean with 0 identifier findings.

## Source-preserving curation

The NWB file preserves all `9,737` trial neural feature arrays and the relative `[0, 0.01, ...]` within-trial timestamps from DANDI `001535` (`0.260608.0617`). To remove calendar dates, `session_start_time`, `timestamps_reference_time`, and `file_create_date` were replaced with the synthetic epoch `1900-01-01T00:00:00.000000+00:00`; `h5py` verification confirmed these edits. The absolute calendar dates should therefore not be interpreted as source acquisition dates.

## Directory layout

```text
LICENSE
README.md
CHANGES
dataset_description.json
participants.tsv
participants.json
.bidsignore
.gitignore
.github/workflows/
├── bids-validation.yml
├── pr-merge.yml
└── version-check.yml
.nemar/metadata.json
sub-BRAVO1/ieeg/
├── sub-BRAVO1_coordsystem.json
├── sub-BRAVO1_electrodes.json
├── sub-BRAVO1_electrodes.tsv
├── sub-BRAVO1_task-bci_channels.tsv
├── sub-BRAVO1_task-bci_ieeg.json
└── sub-BRAVO1_task-bci_ieeg.nwb
```

## Citation and contact

Natraj, Nikhilesh, Ganguly, Karunesh. “Sampling representational plasticity of simple imagined movements across days enables long-term neuroprosthetic control”. https://dandiarchive.org/dandiset/001535/0.260608.0617

## Source and licence

- DANDI dandiset 001535, version 0.260608.0617, doi:10.48324/dandi.001535/0.260608.0617, CC-BY-4.0. Contributors: Natraj, Nikhilesh; Ganguly, Karunesh (NIH is listed on DANDI as funder).
- Paper: Natraj N, et al. *Sampling representational plasticity of simple imagined movements across days enables long-term neuroprosthetic control*. Cell 2025. doi:10.1016/j.cell.2025.02.001.

## Ethics

Approval of the research paradigm and study protocol was obtained by the Committee on Human Research and Institutional Review Boards at the University of California, San Francisco. This study was approved by the US Food and Drug Administration (FDA) under an investigational device exemption (IDE) as part of the BCI for Restoration of Arm and Voice (BRAVO) clinical trial (NCT03698149). (pmc_html:PMC11932800 (doi:10.1016/j.cell.2025.02.001))

## Licence and ethics status (2026-12-21)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in `dataset_description.json`: Approval of the research paradigm and study protocol was obtained by the Committee on Human Research and Institutional Review Boards at the University of California, San Francisco. This study was approved by the US Food and Drug Administration (FDA) under an investigational device exemption (IDE) as part of the BCI for Restoration of Arm and Voice (BRAVO) clinical trial (NCT03698149). (pmc_html:PMC11932800 (doi:10.1016/j.cell.2025.02.001)).

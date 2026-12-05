[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001122-blue)](https://doi.org/10.82901/nemar.nm001122)

# Neonatal EEG Graded for Severity of Background Abnormalities

## What this dataset is

BIDS (raw) EEG dataset: Neonatal EEG Graded for Severity of Background Abnormalities. This deposit contains 53 participant(s); 169 EEG recording(s); task(s): neonatalicu. Source record: https://zenodo.org/records/7477575.
Multichannel neonatal EEG from 53 full-term newborns with hypoxic-ischaemic encephalopathy, recorded in the neonatal intensive care
unit of Cork University Maternity Hospital, Ireland. 169 one-hour EEG epochs (169 h in total), each graded for severity of background
abnormalities (grades 1-4) by two experts with a consensus grade.


## Citation and contact

John M. O'Toole, Sean R. Mathieson, Fabio Magarelli, William P. Marnane, Gordon Lightbody, Geraldine B. Boylan. "Neonatal EEG Graded for Severity of Background Abnormalities". https://zenodo.org/records/7477575. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream release: O'Toole et al., "Neonatal EEG Graded for Severity of Background Abnormalities", Zenodo version 2.0, https://doi.org/10.5281/zenodo.7477575 (CC-BY-4.0).
Data descriptor: https://doi.org/10.1038/s41597-023-02002-8

## What was converted
- The 1-hour EDF files from `EDF_format.zip` are copied unmodified (original sampling rate of 200 or 256 Hz depending on the recorder; no filtering, no
  resampling) into `sub-<baby_ID>/eeg/` as `run-<epoch_number>`. Only EDF header date, patient and recording fields were anonymised.
- All channels are EEG (nine electrodes: F3, F4, C3, C4, O1, O2, T3, T4, Cz); the recording reference stated upstream per file is in `EEGReference`.
- `events.tsv` of each recording holds the upstream consensus grade (`metadata.csv`: grade, EEG quality comment, seizure flag and comment).

## What was left out
- `CSV_format.zip` (the same signals as CSV text), `README.pdf`, and the upstream README/`eeg_grades.csv` (grades are in `events.tsv`).

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 200.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study to collect EEG data at Cork University Maternity Hospital was approved by the Cork Ethics Research Committee. The same ethics committee also approved the Open Access release of the fully and irrevocably anonymised EEG recordings. (doi:10.1038/s41597-023-02002-8 (Scientific Data data descriptor, Methods)).

## At a glance

- 53 participant(s); 169 EEG recording(s); task(s): neonatalicu; device (sidecar): n/a; sampling 200.0 Hz (conversion is signal-identical; details in Conversion above).

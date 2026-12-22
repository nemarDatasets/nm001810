[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001810-blue)](https://doi.org/10.82901/nemar.nm001810)

# Data from P300-based Neurofeedback Training for Attention Enhancement with 4 EEG Electrodes

Data from P300-based Neurofeedback Training for Attention Enhancement with 4 EEG Electrodes (raw EEG).

Source: https://doi.org/10.5281/zenodo.13871218 (CC-BY-4.0).
Protocol paper: https://doi.org/10.2196/46135.

Participants: 10 participants (sub-01 through sub-10, matching upstream Subject-1 through Subject-10). Sessions: 0 (each participant has one calibration recording, eight P300 speller runs, and one evaluation recording, with no ses- level).
Converted recordings: 100 BrainVision EEG recordings in total, sampling rate 500 Hz (500.0 Hz), from the upstream .mat files (calibration-signals.mat -> task-calib, training-run-1..8-raw.mat -> task-p300speller run-01..08, eval-raw.mat -> task-p300eval). Total duration 4.17 hours.
Channel counts: the 10 task-calib recordings have 16 EEG channels (FC1, FC2, C3, Cz, C4, CP1, CP2, P3, Pz, P4, P7, P8, POz, O1, Oz, O2). The 90 task-p300speller and task-p300eval recordings have 4 EEG channels (Pz, POz, P7, P8). Channel units are n/a in channels.tsv.
Omitted upstream files: duplicate OpenViBE .ov recordings, calibration-signal1/2.ov, classifier.cfg, log.txt, and Questionnaire scores.csv.
Units: Channel units are set to n/a because physical voltage units are not explicitly documented in the upstream Zenodo record.

## Ethics Approval

This study has been approved by the Maynooth University Ethics Committee (BSRESC-2022-2474456) and is registered on ClinicalTrials.

Source: https://doi.org/10.2196/46135 (PMC10357369)

## Directory layout

- `CHANGES`: version history.
- `LICENSE`: CC-BY-4.0 license text.
- `README`: this file.
- `dataset_description.json`: BIDS dataset metadata.
- `participants.json` and `participants.tsv`: participant list (sub-01 through sub-10).
- `derivatives/neuralreport/`: NeuralReport quality-control and feasibility report (derivative output, not raw data).
- `sub-01` through `sub-10`: one folder per participant, each with an `eeg/` folder of BrainVision recordings.
- `.bidsignore`, `.gitignore`, `.github/`, `.nemar/`: repository metadata, not part of the dataset.

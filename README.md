[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000808-blue)](https://doi.org/10.82901/nemar.nm000808)

# Charitable crowdfunding donation-intention estimation depending on emotional project images using fNIRS-based functional connectivity (fNIRS)


In short: fNIRS-based functional connectivity for estimating charitable crowdfunding donation intention from emotional project images (Bak et al. 2024).

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1371%2Fjournal.pone.0303144-blue)](https://doi.org/10.1371/journal.pone.0303144)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Charitable fundraising increasingly relies on online crowdfunding platforms. Project images of charitable crowdfunding use emotional appeals to promote helping behavior. Negative emotions are commonly used to motivate helping behavior because the image of a happy child may not motivate donors to ...

## Source

- Repository: figshare (figshare_collection:7223389)
- Dataset DOI: https://doi.org/10.1371/journal.pone.0303144.s001 (https://plos.figshare.com/articles/dataset/25775125)
- Creators (repository metadata): SuJin Bak; Minsun Yeu; Dongwon Min; Jaehoon Lee; Jichai Jeong
- Publication year: 2024
- Licence stated by the source: CC-BY-4.0
- Associated paper: doi:10.1371/journal.pone.0303144 (Charitable crowdfunding donation-intention estimation depending on emotional project images using fNIRS-based functional connectivity) [paper link (confirmed, repo;title)]

## Contents of this copy

- Recordings converted: 64 SNIRF recordings across 64 participants (`sub-01` to `sub-64`, 0 sessions); 30 channels per recording (15 source-detector pairs x 2 wavelengths, 780 and 850 nm); sampling rate 8.14 Hz (8.138 Hz); total duration: 6.025 h; license: CC-BY-4.0 (`LICENSE`).
- fNIRS recording files found by the census, by format: {'table': 64}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'tif': 6, 'xls': 2}. They stay available from the source repository.
- Tasks (BIDS task labels): donation (only the negative-image condition is present in the released archive).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 1920}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 64 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Referring to Ref.[16], per the task group, the target sample size of 64 individuals was determined based on assumptions of a moderate effect size (α = 0.05, pow"
- Paper text on mean age (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Thus, 64 people (32 males and 32 females) from Korea University between 20 and 33 (mean and standard deviation of age: M = 25.67 sd = 2.69 years) participated i"
- Paper text on sex split (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Thus, 64 people (32 males and 32 females) from Korea University between 20 and 33 (mean and standard deviation of age: M = 25.67 sd = 2.69 years) participated i"

## Conversion

- signal tables were written to SNIRF 1.1. Raw light-intensity columns became CW amplitude channels (SNIRF dataType 1, one channel per source-detector pair and wavelength); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- OBELAB NIRSIT Lite xlsx per participant with the two wavelengths in two sheets D780 and D850 (row 1 'SNR : ' + 15 values, row 2 'Time, Marker, ch1..ch15', then samples; lane 7 tables inspect/figshare_collection_7223389.txt) merged into one recording. Paper (PMC11078340): "A high-density fNIRS device (NIRSIT Lite", "five dual-wavelength (780/850 nm) laser diodes and seven photodetectors, resulting in 15 channels"; paper PLoS One 2024 doi 10.1371/journal.pone.0303144 (PMC11078340): "The optical signal variation of each channel was sampled at 8.138 Hz" (= the 0.12288 s Time steps); time from the Time column
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-to-BIDS participant mapping table is omitted from public BIDS distribution for privacy.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Notes from the readers: one recording released as 1 files (d780, d850); channels merged, time from the first file; signal table without a probe layout: source/detector indices are the table channel numbers.

## Known issues

- Raw light intensity as released contains zero or negative samples in 2 of 64 runs (3 of 1920 channel recordings; 0.1% of all samples). Light intensity is positive, so these are dark or disconnected channels, or values from which the device or export subtracted an offset; the release does not say which. The values are kept as released, so a logarithmic optical-density conversion is undefined for these samples.
- Channel status: S2_D2 in sub-49 (780 and 850 nm) has no sample above zero and is marked `bad` in its `*_channels.tsv`. The other 1,918 channels are marked `good`. No channel stays at an upper limit.
- Weak signals to check: in nine channels, 50 to 53% of the samples repeat the one before (sub-11 S12_D12 780; sub-11 S12_D12 850; sub-15 S12_D12 850; sub-16 S12_D12 780; sub-17 S11_D11 780; sub-29 S12_D12 780; sub-32 S12_D12 780; sub-43 S12_D12 780; sub-49 S12_D12 780). They are still marked `good`. The values are whole numbers and these signals are small, so most repeats come from rounding, not from a dead channel: in windows of one second, the signal is flat in at most 4.4% of the windows. A heartbeat is clearly visible in the spectrum of three of them (sub-29, sub-43 and sub-49) and weak in the other six. Another 28 channels repeat 45 to 50% of the samples.
- Paper/report check, placement.n_sources: the paper states 5 (doi:10.1371/journal.pone.0303144, page 3, paragraph 18); the deposited data show 15. The data were kept as released (raw data are the reference).
- Paper/report check, placement.n_detectors: the paper states 7 (doi:10.1371/journal.pone.0303144, page 3, paragraph 18); the deposited data show 15. The data were kept as released (raw data are the reference).

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 640 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.

## Known gaps

- only the 'negative' folder is in the released zip.
- channel source/detector pairing only in the paper's Fig 1: source/detector indices are the channel numbers 1-15.
- Short_ch (ch16-21, all 0 in the inspected file) and Add_info (IMU, gains) sheets not converted; signal unit not stated -> n/a.
- Marker codes from the D780 sheet kept as trial_type codes (meaning not stated in the release); the D850 Marker column is identical in the checked file.

## Source data, code and quality checks

- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK (earlier sample check noted 7% non-positive channels; full 64-run scan above finds 3 of 1920 channel recordings, 0.1% of all samples); channel layout CONSISTENT, 6 outlier recordings.

## Paper and verification

- Paper: SuJin Bak (first author) (2024). Charitable crowdfunding donation-intention estimation depending on emotional project images using fNIRS-based functional connectivity. PLoS ONE. https://doi.org/10.1371/journal.pone.0303144
- Association with this dataset: confirmed (data statement: figshare collection 7223389 carries the paper's abstract; deposit cites the paper DOI / deposit ReferencesAndLinks doi:10.1371/journal.pone.0303 ...; N: 64 participants / deposit 64 sub-* folders; task: online donation task with positive/negative/neutral project images / deposit TaskName donation; device: NIRSIT Lite (OBELAB), 780/850 nm, 8.138 Hz, 5 sources x 7 detectors, 15 channels / deposit OBELAB NIRSIT Lite, 8.13802 Hz, 780/850, 15 pairs; authors: Bak S., Yeu M., Min D., Lee J., Jeong J. (PLOS ONE 2024) / deposit Authors: SuJin Bak; Minsun Yeu; Dongwon Min; Jaehoon Lee; Jichai Jeong).
- Agrees (6): device.make (OBELAB); device.model (NIRSIT Lite); device.wavelengths_nm (780, 850); device.sampling_rate_hz (8.138); placement.n_channels (15); participants.n (64).
- Filled in from the paper (1): EthicsApprovals = All experimental procedures were approved by the Korea University Institutional Review Board (KUIRB-2022-0318-01). in dataset_description.json (doi:10.1371/journal.pone.0303144, page 3, paragraph 18).
- Stated by the paper, not in the BIDS metadata of this deposit (not written into data or participant files) (7): placement.sd_distance_mm (30); placement.regions (prefrontal cortex (right and left)); participants.age_mean (25.67); participants.age_sd (2.69); participants.age_range (20, 33); participants.age_unit (years); participants.population (adults).
- Disagrees (2): placement.n_sources: deposit 15, paper 5; placement.n_detectors: deposit 15, paper 7. The data were kept; see Known issues.
- Ethics (paper): "All experimental procedures were approved by the Korea University Institutional Review Board (KUIRB-2022-0318-01)." (doi:10.1371/journal.pone.0303144, page 3, paragraph 18); consent: "All participants provided written informed consent to participate in the study.".
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 64 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## Directory layout

- `code/`: conversion, processing, and quality-check scripts.
- `.bidsignore`, `CHANGES`, `LICENSE`, `README`, `dataset_description.json`, `participants.json`, `participants.tsv`, `task-donation_events.json`: dataset-level BIDS metadata, official license text, participant table, and root event definitions.
- `sub-01/nirs/` .. `sub-64/nirs/` (64 participants, 64 SNIRF recordings): `*_task-donation_nirs.snirf`, `*_task-donation_nirs.json`, `*_task-donation_channels.tsv` (30 channels/run at 8.14 Hz / 8.138 Hz), `*_task-donation_events.tsv`, `*_optodes.tsv`, `*_coordsystem.json`.
- `derivatives/neuralreport/`: derived BIDS outputs (`README.md`, `dataset_description.json`, `report.html`, `summary.json`).

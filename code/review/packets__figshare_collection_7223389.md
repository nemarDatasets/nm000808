# Review packet: figshare_collection_7223389

- cid: figshare_collection:7223389 | family: table | census format: generic:xlsx | device: unknown | licence: unknown | census hours 6.03 | census participants 64
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_collection_7223389/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/7c18783a3b/scripts/fnirs_bids (commit 7c18783a3b)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/7c18783a3b/scripts/fnirs_bids/configs/figshare_collection_7223389.json

## Gate report
```json
{
 "id": "figshare_collection_7223389",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1921,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1344,
   "warning:JSON_KEY_RECOMMENDED": 577
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 64,
  "ok": 64,
  "data_exact": 64,
  "n_times_ok": 64,
  "time_equal": 64,
  "mne_ok": 64
 },
 "events": {
  "expected": 640,
  "tsv": 640,
  "src_stim_rows": 640,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 390,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 390,
 "bytes": 49926997,
 "subjects": 64,
 "hours": 6.025,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 64, 'duplicates_by_fingerprint': 0}; selected 64; ok 64; fail 0; subjects 64 (census measured 64); hours 6.025; subject rules {'regex': 64}
- errors: 0
- first and last recordings (of 64):
  - {"bids": "sub-01/nirs/sub-01_task-donation_nirs.snirf", "n_times_src": 2755, "n_times_out": 2755, "n_ch_src": 30, "data_exact": true, "time_equal": true, "events_src": 10, "events_tsv": 10, "events_from": "reader_stim", "fs": 8.13802, "duration_s": 338.534, "pos_dim": 0, "mne_ok": true, "notes": ["one recording released as 1 files (d780, d850); channels merged, time from the first file", "signal table without a probe layout: source/detector indices are the table channel numbers"], "types": {"NIRSCWAMPLITUDE": 30}}
  - {"bids": "sub-10/nirs/sub-10_task-donation_nirs.snirf", "n_times_src": 2704, "n_times_out": 2704, "n_ch_src": 30, "data_exact": true, "time_equal": true, "events_src": 10, "events_tsv": 10, "events_from": "reader_stim", "fs": 8.13802, "duration_s": 332.268, "pos_dim": 0, "mne_ok": true, "notes": ["one recording released as 1 files (d780, d850); channels merged, time from the first file", "signal table without a probe layout: source/detector indices are the table channel numbers"], "types": {"NIRSCWAMPLITUDE": 30}}
  - {"bids": "sub-11/nirs/sub-11_task-donation_nirs.snirf", "n_times_src": 2766, "n_times_out": 2766, "n_ch_src": 30, "data_exact": true, "time_equal": true, "events_src": 10, "events_tsv": 10, "events_from": "reader_stim", "fs": 8.13802, "duration_s": 339.886, "pos_dim": 0, "mne_ok": true, "notes": ["one recording released as 1 files (d780, d850); channels merged, time from the first file", "signal table without a probe layout: source/detector indices are the table channel numbers"], "types": {"NIRSCWAMPLITUDE": 30}}
  - {"bids": "sub-08/nirs/sub-08_task-donation_nirs.snirf", "n_times_src": 2782, "n_times_out": 2782, "n_ch_src": 30, "data_exact": true, "time_equal": true, "events_src": 10, "events_tsv": 10, "events_from": "reader_stim", "fs": 8.13802, "duration_s": 341.852, "pos_dim": 0, "mne_ok": true, "notes": ["one recording released as 1 files (d780, d850); channels merged, time from the first file", "signal table without a probe layout: source/detector indices are the table channel numbers"], "types": {"NIRSCWAMPLITUDE": 30}}
  - {"bids": "sub-09/nirs/sub-09_task-donation_nirs.snirf", "n_times_src": 2687, "n_times_out": 2687, "n_ch_src": 30, "data_exact": true, "time_equal": true, "events_src": 10, "events_tsv": 10, "events_from": "reader_stim", "fs": 8.13802, "duration_s": 330.179, "pos_dim": 0, "mne_ok": true, "notes": ["one recording released as 1 files (d780, d850); channels merged, time from the first file", "signal table without a probe layout: source/detector indices are the table channel numbers"], "types": {"NIRSCWAMPLITUDE": 30}}
- aggregates over recordings: {'data_exact': 64, 'time_equal': 64, 'mne_ok': 64, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 64, 'events_from_reader_stim': 64}

## Tree (top level + first subject; tree total 390 files)
- .git
- .gitignore
- .nemar
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-16
- sub-17

## dataset_description.json
```
{
  "Name": "Charitable crowdfunding donation-intention estimation depending on emotional project images using fNIRS-based functional connectivity (fNIRS)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "SuJin Bak",
    "Minsun Yeu",
    "Dongwon Min",
    "Jaehoon Lee",
    "Jichai Jeong"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.1371/journal.pone.0303144"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "7c18783a3b",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.1371/journal.pone.0303144"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1371/journal.pone.0303144)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-02
sub-03
sub-04
sub-05
sub-06
sub-07
sub-08
sub-09
sub-10
sub-11
sub-12
sub-13
sub-14
sub-15
sub-16
sub-17
sub-18
sub-19
sub-20
sub-21
sub-22
sub-23
sub-24
sub-25
sub-26
sub-27
sub-28
sub-29
sub-30
sub-31
sub-32
sub-33
sub-34
sub-35
sub-36
sub-37
sub-38
sub-39
sub-40
sub-41
sub-42
sub-43
sub-44
sub-45
sub-46
sub-47
sub-48
sub-49
sub-50
sub-51
sub-52
sub-53
sub-54
sub-55
sub-56
sub-57
sub-58
sub-59
sub-60
sub-61
sub-62
sub-63
sub-64

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Charitable crowdfunding donation-intention estimation depending on emotional project images using fNIRS-based functional connectivity (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Charitable fundraising increasingly relies on online crowdfunding platforms. Project images of charitable crowdfunding use emotional appeals to promote helping behavior. Negative emotions are commonly used to motivate helping behavior because the image of a happy child may not motivate donors to [...]

## Source

- Repository: figshare (figshare_collection:7223389)
- Dataset DOI: https://doi.org/10.1371/journal.pone.0303144
- Creators (repository metadata): SuJin Bak; Minsun Yeu; Dongwon Min; Jaehoon Lee; Jichai Jeong
- Publication year: 2024
- Licence stated by the source: CC-BY-4.0
- Associated paper: doi:10.1371/journal.pone.0303144 (Charitable crowdfunding donation-intention estimation depending on emotional project images using fNIRS-based functional connectivity) [paper link (confirmed, repo;title)]

## Contents of this copy

- Recordings converted: 64 of 64 selected (table files in the release); subjects: 64; total duration: 6.025 h.
- fNIRS recording files found by the census, by format: {'table': 64}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'xlsx': 64, 'tif': 6, 'xls': 2}. They stay available from the source repository.
- Tasks (BIDS task labels): donation.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 1920}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 64 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Referring to Ref.[16], per the task group, the target sample size of 64 individuals was determined based on assumptions of a moderate effect size (α = 0.05, pow"
- Paper text on mean age (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Thus, 64 people (32 males and 32 females) from Korea University between 20 and 33 (mean and standard deviation of age: M = 25.67 sd = 2.69 years) participated i"
- Paper text on sex split (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Thus, 64 people (32 males and 32 females) from Korea University between 20 and 33 (mean and standard deviation of age: M = 25.67 sd = 2.69 years) participated i"

## Conversion

- signal tables were written to SNIRF 1.1. Raw light-intensity columns became CW amplitude channels (SNIRF dataType 1, one channel per source-detector pair and wavelength); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- OBELAB NIRSIT Lite xlsx per participant with the two wavelengths in two sheets D780 and D850 (row 1 'SNR : ' + 15 values, row 2 'Time, Marker, ch1..ch15', then samples; lane 7 tables inspect/figshare_collection_7223389.txt) merged into one recording. Paper (PMC11078340): "A high-density fNIRS device (NIRSIT Lite", "five dual-wavelength (780/850 nm) laser diodes and seven photodetectors, resulting in 15 channels"; paper PLoS One 2024 doi 10.1371/journal.pone.0303144 (PMC11078340): "The optical signal variation of each channel was sampled at 8.138 Hz" (= the 0.12288 s Time steps); time from the Time column
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 64 of 64 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: one recording released as 1 files (d780, d850); channels merged, time from the first file; signal table without a probe layout: source/detector indices are the table channel numbers.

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


```
## sample sub-01/nirs/sub-01_task-donation_nirs.json
```
{
  "TaskName": "donation",
  "SamplingFrequency": 8.13802,
  "NIRSChannelCount": 30,
  "NIRSSourceOptodeCount": 15,
  "NIRSDetectorOptodeCount": 15,
  "RecordingDuration": 338.534,
  "RecordingType": "continuous"
}

```
## sample sub-01/nirs/sub-01_task-donation_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 780	NIRSCWAMPLITUDE	S1	D1	780.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S2_D2 780	NIRSCWAMPLITUDE	S2	D2	780.0	n/a	good
S2_D2 850	NIRSCWAMPLITUDE	S2	D2	850.0	n/a	good
S3_D3 780	NIRSCWAMPLITUDE	S3	D3	780.0	n/a	good
S3_D3 850	NIRSCWAMPLITUDE	S3	D3	850.0	n/a	good
S4_D4 780	NIRSCWAMPLITUDE	S4	D4	780.0	n/a	good
S4_D4 850	NIRSCWAMPLITUDE	S4	D4	850.0	n/a	good
S5_D5 780	NIRSCWAMPLITUDE	S5	D5	780.0	n/a	good
S5_D5 850	NIRSCWAMPLITUDE	S5	D5	850.0	n/a	good
S6_D6 780	NIRSCWAMPLITUDE	S6	D6	780.0	n/a	good
S6_D6 850	NIRSCWAMPLITUDE	S6	D6	850.0	n/a	good
S7_D7 780	NIRSCWAMPLITUDE	S7	D7	780.0	n/a	good
S7_D7 850	NIRSCWAMPLITUDE	S7	D7	850.0	n/a	good
S8_D8 780	NIRSCWAMPLITUDE	S8	D8	780.0	n/a	good
S8_D8 850	NIRSCWAMPLITUDE	S8	D8	850.0	n/a	good
S9_D9 780	NIRSCWAMPLITUDE	S9	D9	780.0	n/a	good
S9_D9 850	NIRSCWAMPLITUDE	S9	D9	850.0	n/a	good
S10_D10 780	NIRSCWAMPLITUDE	S10	D10	780.0	n/a	good
S10_D10 850	NIRSCWAMPLITUDE	S10	D10	850.0	n/a	good
S11_D11 780	NIRSCWAMPLITUDE	S11	D11	780.0	n/a	good
S11_D11 850	NIRSCWAMPLITUDE	S11	D11	850.0	n/a	good
S12_D12 780	NIRSCWAMPLITUDE	S12	D12	780.0	n/a	good
S12_D12 850	NIRSCWAMPLITUDE	S12	D12	850.0	n/a	good
S13_D13 780	NIRSCWAMPLITUDE	S13	D13	780.0	n/a	good
S13_D13 850	NIRSCWAMPLITUDE	S13	D13	850.0	n/a	good
S14_D14 780	NIRSCWAMPLITUDE	S14	D14	780.0	n/a	good
S14_D14 850	NIRSCWAMPLITUDE	S14	D14	850.0	n/a	good
S15_D15 780	NIRSCWAMPLITUDE	S15	D15	780.0	n/a	good
S15_D15 850	NIRSCWAMPLITUDE	S15	D15
```
## sample sub-01/nirs/sub-01_task-donation_events.tsv
```
onset	duration	trial_type	value
28.01664	n/a	1	1.0
54.19008	n/a	11	1.0
89.82528	n/a	1	1.0
115.99872	n/a	11	1.0
151.63392	n/a	1	1.0
177.5616	n/a	11	1.0
213.31968	n/a	1	1.0
239.37024	n/a	11	1.0
275.12832	n/a	1	1.0
301.17888	n/a	11	1.0

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
S8	source	n/a	n/a	n/a	n/a	n/a	n/a
S9	source	n/a	n/a	n/a	n/a	n/a	n/a
S10	source	n/a	n/a	n/a	n/a	n/a	n/a
S11	source	n/a	n/a	n/a	n/a	n/a	n/a
S12	source	n/a	n/a	n/a	n/a	n/a	n/a
S13	source	n/a	n/a	n/a	n/a	n/a	n/a
S14	source	n/a	n/a	n/a	n/a	n/a	n/a
S15	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a
D3	detector	n/a	n/a	n/a	n/a	n/a	n/a
D4	detector	n/a	n/a	n/a	n/a	n/a	n/a
D5	detector	n/a	n/a	n/a	n/a	n/a	n/a
D6	detector	n/a	n/a	n/a	n/a	n/a	n/a
D7	detector	n/a	n/a	n/a	n/a	n/a	n/a
D8	detector	n/a	n/a	n/a	n/a	n/a	n/a
D9	detector	n/a	n/a	n/a	n/a	n/a	n/a
D10	detector	n/a	n/a	n/a	n/a	n/a	n/a
D11	detector	n/a	n/a	n/a	n/a	n/a	n/a
D12	detector	n/a	n/a	n/a	n/a	n/a	n/a
D13	detector	n/a	n/a	n/a	n/a	n/a	n/a
D14	detector	n/a	n/a	n/a	n/a	n/a	n/a
D15	detector	n/a	n/a	n/a	n/a	n/a	n/a

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```

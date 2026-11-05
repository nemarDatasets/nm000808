VERDICT: FIX

# QA review: figshare_collection_7223389 (charitable crowdfunding donation intention, OBELAB NIRSIT Lite, lane 7 rv_00)

## Summary
64 `negative/subject<k>.xlsx` files (PLOS One S1 File, pone.0303144.s001.zip) were merged across sheets D780 and D850 into 64 SNIRF files: sub-01..64, task-donation,
30 CW channels, 8.138 Hz, time from the Time column, 640 Marker events. Snapshot 9572e5c44c. My own openpyxl read of the source agrees with the output.
The gates pass. Two P1 metadata errors, both fixable in the config: the licence is stated as unknown although the source file is CC BY 4.0, and the Name/README title is garbled (title repeated and cut off).

## Findings

### P1-1 Licence: the source is CC BY 4.0, not "unknown"
- Evidence: figshare API `articles/25775125` (S1 File, doi 10.1371/journal.pone.0303144.s001, file pone.0303144.s001.zip = the converted zip) gives
  `license: CC BY 4.0`. The tree has dataset_description `"License": "unknown"`, the README says "Licence stated by the source: unknown (no licence stated; private copy,
  not for redistribution)", and the first Known gaps line says "no licence stated by the source". All three are false.
- Fix (config): `"license": "CC-BY-4.0"`. The README licence line and the gap line then follow.

### P1-2 Name / README title garbled
- Evidence: dataset_description Name and README H1 = "Charitable crowdfunding ... fNIRS-based functional connectivity Charitable crowdfunding donation-intention
  estimation depending on": the title repeated and cut off mid-phrase. The figshare collection title (API) is the plain paper title.
- Fix (config): `"name": "Charitable crowdfunding donation-intention estimation depending on emotional project images using fNIRS-based functional connectivity (fNIRS)"`.

### P2-1 SourceDatasets / "Dataset DOI" point to the paper, not the data file
- Evidence: SourceDatasets `{"DOI": "doi:10.1371/journal.pone.0303144"}` with no URL; README "Dataset DOI: https://doi.org/10.1371/journal.pone.0303144". The data DOI is
  10.1371/journal.pone.0303144.s001 (figshare article 25775125, collection 7223389).
- Fix (NEEDS_CODE or a config hook for source DOI/URL): SourceDatasets `{"DOI": "doi:10.1371/journal.pone.0303144.s001", "URL": "https://figshare.com/articles/dataset/25775125"}`
  and keep the paper DOI in ReferencesAndLinks.

### P2-2 Source/detector indices are channel numbers (15 S x 15 D), not the device's 5 sources / 7 detectors
- Evidence: nirs.json NIRSSourceOptodeCount 15, NIRSDetectorOptodeCount 15; channels S<k>_D<k>. The README states this clearly, and known_gaps
  points to the paper's Fig 1 for the real pairing. This is acceptable as documented. A config `pairs` list from Fig 1 would make the probe truthful; do not guess it.

### P3-1 Release content scope
- Only the "negative" folder exists in the zip (stated). The paper reports 64 participants (32 M / 32 F), which matches the 64 files; the README quotes the paper and labels the quotes as paper text. No action.

## Checks performed
- Packet (08:24:00) newer than gate (08:23:17): used, plus the tree README (full Known gaps list includes Short_ch/Add_info and Marker-code notes).
- gate_report: validator 0 errors, roundtrip 64/64 exact, events 640 = src 640, privacy 0 findings.
- Independent check (not the converter's reader) on subject1.xlsx -> sub-01 with openpyxl + h5py: sheets [D780, D850, Short_ch, Add_info]; 2755 samples per sheet;
  the D780 and D850 Time columns are identical; Marker columns identical (values 0, 1, 11), so taking markers from D780 loses nothing; SNIRF measurementList order S1 wl1, S1 wl2, ...;
  wavelengths [780, 850]; SNIRF channel S5/850 equals source D850 ch5 exactly; SNIRF time[0:2] = source Time 0.24576, 0.36864.
- events.tsv sub-01: 10 events (codes 1 / 11 alternating), duration n/a, onsets relative to time[0].
- metaDataTags: SubjectID '01', MeasurementDate/Time 'unknown' (no identifiers). subject_map: source codes are plain integers.
- Subject count 64 = census 64 = paper 64. Authors = repository creators. fs 8.138 Hz sourced from the paper and consistent with the 0.12288 s Time step.

## Not covered
- Only subject1 was checked independently; the others rely on the gate round trip. Short_ch zero-content claim not re-verified beyond the l7 note.

## PROPOSED_CONFIG
```json
{
 "reader": "table",
 "include_regex": "Some donation dataset/negative/subject\\d+\\.xlsx$",
 "group": {
  "key_regex": "(?P<key>subject\\d+)\\.xlsx$",
  "roles": {
   "d780": {
    "regex": "\\.xlsx$",
    "table": {"kind": "xlsx", "sheet": "D780", "skiprows": 1, "header": true, "time_col": "Time", "columns": "^ch\\d+$",
              "channel_regex": "^ch(\\d+)$", "kind_map": {"raw:780": "."}, "marker_col": "Marker"}
   },
   "d850": {
    "regex": "\\.xlsx$",
    "table": {"kind": "xlsx", "sheet": "D850", "skiprows": 1, "header": true, "time_col": "Time", "columns": "^ch\\d+$",
              "channel_regex": "^ch(\\d+)$", "kind_map": {"raw:850": "."}}
   }
  }
 },
 "table": {"kind": "xlsx", "sheet": "D780", "skiprows": 1, "header": true, "time_col": "Time", "columns": "^ch\\d+$",
           "channel_regex": "^ch(\\d+)$", "kind_map": {"raw:780": "."}, "marker_col": "Marker"},
 "subject_regex": "subject(\\d+)\\.xlsx$",
 "task": "donation",
 "name": "Charitable crowdfunding donation-intention estimation depending on emotional project images using fNIRS-based functional connectivity (fNIRS)",
 "license": "CC-BY-4.0",
 "sidecar_meta": {"ManufacturerName": "OBELAB", "Model": "NIRSIT Lite"},
 "table_note": "OBELAB NIRSIT Lite xlsx per participant with the two wavelengths in two sheets D780 and D850 (row 1 'SNR : ' + 15 values, row 2 'Time, Marker, ch1..ch15', then samples; lane 7 tables inspect/figshare_collection_7223389.txt) merged into one recording. Paper (PMC11078340): \"A high-density fNIRS device (NIRSIT Lite\", \"five dual-wavelength (780/850 nm) laser diodes and seven photodetectors, resulting in 15 channels\"; paper PLoS One 2024 doi 10.1371/journal.pone.0303144 (PMC11078340): \"The optical signal variation of each channel was sampled at 8.138 Hz\" (= the 0.12288 s Time steps); time from the Time column",
 "known_gaps": [
  "only the 'negative' folder is in the released zip",
  "channel source/detector pairing only in the paper's Fig 1: source/detector indices are the channel numbers 1-15",
  "Short_ch (ch16-21, all 0 in the inspected file) and Add_info (IMU, gains) sheets not converted; signal unit not stated -> n/a",
  "Marker codes from the D780 sheet kept as trial_type codes (meaning not stated in the release); the D850 Marker column is identical in the checked file"
 ]
}
```

## NEEDS_CODE
- SourceDatasets/"Dataset DOI" should be the data DOI 10.1371/journal.pone.0303144.s001 + figshare URL rather than the paper DOI (P2-1); no config key exists for it.

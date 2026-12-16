[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001473-blue)](https://doi.org/10.82901/nemar.nm001473)

# Visually Validated Semi-Automatic High-Frequency Oscillation Detection Aides The Delineation Of Epileptogenic Regions During Intra-Operative Electrocorticography.

## What this dataset is

BIDS (derivative) iEEG dataset: Visually Validated Semi-Automatic High-Frequency Oscillation Detection Aides The Delineation Of Epileptogenic Regions During Intra-Operative Electrocorticography.. This deposit contains 17 participant(s); 325 iEEG recording(s); task(s): intraop. Source record: https://zenodo.org/records/1242647.
NEMAR BIDS release of Zenodo record 10.5281/zenodo.1242647. The record is openly released under CC-BY-4.0.

## THESE ARE HFO-CENTRED CLIPS, NOT CONTINUOUS RECORDINGS
The upstream Zenodo release contains only short single-channel clips (median about 0.6 s; 2000 Hz) cut around automatically detected
high-frequency oscillations (ripples and fast ripples), plus detection tables and MATLAB analysis code. This NEMAR BIDS
revision distributes only the converted float32 BrainVision iEEG clips and per-clip event tables (`upstream source (10.5281/zenodo.1242647, not bundled here) and `upstream source (10.5281/zenodo.1242647, not bundled here)
are not bundled). The intra-operative block recordings the clips were cut from (blocks of 111-600 s) are NOT in the
upstream release and are NOT in this dataset. Each run
here is one bipolar channel of one block: that channel's clips concatenated one after another, so every run is
discontinuous at every clip boundary (`RecordingType` = epoched); clips of one channel can overlap in time in the block (for
example a ripple clip and a fast-ripple clip of the same event), and the gaps between clips are not recorded anywhere. Do
not analyse a run as a continuous signal, and do not compute rates, background statistics or connectivity from it.


## Citation and contact

Shennan Weiss. "Visually Validated Semi-Automatic High-Frequency Oscillation Detection Aides The Delineation Of Epileptogenic Regions During Intra-Operative Electrocorticography.". https://zenodo.org/records/1242647. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source and licence
- Zenodo: Shennan Weiss (Thomas Jefferson University), "Visually validated semi-automatic high-frequency oscillation
  detection aides the delineation of epileptogenic regions during intra-operative electrocorticography." (2018),
  doi:10.5281/zenodo.1242647. Record text: "Processed data necessary and sufficient to reproduce manuscript findings."
- Licence stated by the record: "Creative Commons Attribution 4.0 International" (CC-BY-4.0).
- Paper: Weiss SA et al., Clinical Neurophysiology 2018, doi:10.1016/j.clinph.2018.06.030.

## Contents
- 17 patients (`sub-MSEL<number>` = release `MSEL_<number>_OR`), 25 distinct clip sets (patient x block),
  325 runs (one per block and bipolar channel with at least one clip), 13605 clips, 2.3702 h of clip signal in
  total (sum of clip durations). The clips cover 0.8399 h of block time (union of clip windows over all channels);
  the released blocks lasted 2.800 h in total, but only the clips are available.
- File names: `sub-<pt>_task-intraop_acq-<channel>_run-<block>_ieeg`; `<channel>` = release bipolar channel label without
  the underscore; `<block>` = release `file_block`. Where the dsp_ and meta_dsp_ copies of one block hold DIFFERENT clip sets
  (MSEL_00792 block 2, MSEL_00962 block 1), both are written, with `dsp` or `meta` appended to the acq label. Identical copies
  (20 files) were deduplicated and written once during conversion.
- Values and precision: distributed signals are IEEE **float32** BrainVision files. Each written value equals the float32
  cast of the upstream float64 value (verified by read-back for every run). Because the upstream float64 values are not
  exact float32 values and are not ADC-quantized, the distributed float32 runs differ from the upstream values by at most
  5.96e-08 relative (standard float32 rounding).
- Original float64 files and conversion/precision reports (not bundled): neither `upstream source (10.5281/zenodo.1242647, not bundled here) nor `upstream source (10.5281/zenodo.1242647, not bundled here) is present in
  this revision. The original float64 `.mat` files, event detection tables (`cMSEL_*`, `ezTop_*`), SVM models,
  resected/unresected CSV tables, and MATLAB analysis code are not bundled here and remain available from the pinned Zenodo
  v1 source record (`https://zenodo.org/records/1242647`, `doi:10.5281/zenodo.1242647`, version 1). The internal conversion
  and precision reports (`conversion_report.json`, `precision_report.json`) and conversion script (`dep1023d_conv.py`)
  generated during packaging are not bundled in this release and are not separately published.
- `events.tsv`: one row per clip: `ripple_clip` / `fast_ripple_clip`, release clip index, channel, the release
  `*_clip_abs_t` (time of the first and last clip sample in the block, s) and the two `*_clip_event_t` values as released.
- No electrode coordinates and no demographic data are in the release. `PowerLineFrequency` is not stated (`n/a`).

## Review notes (Julien Gadonneix report, Oct 2026)

- `meta_dsp_MSEL_01132_OR_bp_2.mat` is a content copy of `bp_3` (identical to `dsp_MSEL_01132_OR_bp_3.mat`); it was deduplicated
  and written once, as block 3 (internal conversion report not bundled in this release). Block 2 of MSEL_01132 comes from
  `dsp_MSEL_01132_OR_bp_2.mat` only.
- **Count once:** for MSEL_00792 block 2 and MSEL_00962 block 1 both clip sets are written (`<channel>` and `<channel>meta`); they come
  from the same block and their clips may overlap in time, so durations of the two versions must not be added.

## Ethics

Mayo Clinic Institutional Review Board (retrospective study with informed consent waived; Weiss et al. 2018, Clinical Neurophysiology, doi:10.1016/j.clinph.2018.06.030).

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Mayo Clinic Institutional Review Board (retrospective study with informed consent waived; Weiss et al. 2018, Clinical Neurophysiology, doi:10.1016/j.clinph.2018.06.030)..

## At a glance

- 17 participant(s); task(s): intraop (conversion is preserving BIDS structure; details in Conversion below).

## Conversion

Converted to BIDS iEEG (`DatasetType`: `derivative`) using Authors' HFO detection pipeline (release DSP_data_bp structs), dep1023d_conv.py preserving BIDS structure. Sidecar sampling frequency: 2000.0 Hz.

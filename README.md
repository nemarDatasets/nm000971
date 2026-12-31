[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000971-blue)](https://doi.org/10.82901/nemar.nm000971)

# Frontal Hemodynamic Responses and Inter-Brain Synchrony During Shared Exposure to Differing Naturalistic Stimuli: fNIRS of 46 pairs (audio, comic and horror stimuli)

Source: doi:10.5281/zenodo.24202317 (CC-BY-4.0). Authors as listed by the Zenodo record: Xusheng Fang, Shane O'Mara.
Related publication: https://doi.org/10.64898/2026.11.17.767060

This is a BIDS-NIRS conversion of 92 recording file(s) from 92 participant label(s).
Subject, task and run labels are derived from the upstream file names; see participants.json for what each column means and how much the source documents it.

## What was changed
- Signal arrays, time vectors, wavelengths and optode positions are copied unchanged from the source files.
- The SNIRF metadata tags are reduced to subject ID, units, and measurement date and time, which read 'unknown'; `acq_time` in the scans files is n/a. Removed tags: DPF, DeviceFW, DeviceID, DeviceManufacturer, ExportDate, ExportTime, RecordingApp, SampleRate.
- The recording day and a time of day are still in all 92 SNIRF files, in places that usual SNIRF readers do not show (unused bytes and HDF5 time stamps).
- Files have BIDS names.

## Channel quality
- Eight channels in four recordings are marked `bad`, with the reason in `status_description`: `S6_D6` and `S8_D6` at both wavelengths in `sub-stranger10d215`, `S6_D4` at 755 nm in `sub-stranger12d330`, `S4_D2` at 842 nm in `sub-stranger15d330`, and `S3_D3` at both wavelengths in `sub-stranger21d215`.
- Three more channels in `sub-stranger12d330` are weak and stay `good`, because the heartbeat test does not work in this recording: `S4_D4` at both wavelengths and `S6_D4` at 842 nm.

## Optode positions
Positions are kept inside each SNIRF file (probe group, units per LengthUnit) exactly as the source gives them. No optodes.tsv/coordsystem.json is written because the source does not state the coordinate system.

## Not stated by the source
- The coordinate system of the optode positions (positions are kept only inside the SNIRF files).

## Ethics
Ethics statement, verbatim from the Ethics Statement of Fang, Byrd, Ahmad, Tropea & O'Mara, bioRxiv preprint doi:10.64898/2026.11.17.767060 (same 92 female participants in 46 dyads; its data availability statement points to Zenodo):

> The study involving human participants was reviewed and approved by the Research Ethics Committee of the School of Psychology at Trinity College Dublin (REAMs No. 5291; approval letter dated 19 January 2026). The study was conducted in accordance with applicable institutional and national ethical requirements. All participants provided written informed consent prior to participation.

## Citation and contact

Xusheng Fang, Shane O'Mara. "Frontal Hemodynamic Responses and Inter-Brain Synchrony During Shared Exposure to Differing Naturalistic Stimuli". https://zenodo.org/records/24202317 (doi:10.5281/zenodo.24202317). This deposit is a signal-identical BIDS conversion of that release.

## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-4.0.
- Ethics approvals recorded in dataset_description.json: The study involving human participants was reviewed and approved by the Research Ethics Committee of the School of Psychology at Trinity College Dublin (REAMs No. 5291; approval letter dated 19 January 2026). The study was conducted in accordance with applicable institutional and national ethical requirements. All participants provided written informed consent prior to participation.

## At a glance

- 92 participant(s); 92 SNIRF recording(s); task(s): coviewing; device (sidecar): Artinis Brite; sampling 25.000057220458984 Hz (conversion is signal-identical; details in the dataset metadata).

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: dataset overview, conversion notes, citation, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: CC-BY-4.0 license text.
- `participants.tsv` / `participants.json`: participant table (92 participants with dyad, group, device_serial, and order_code metadata).
- `sub-*/sub-*_scans.tsv` and `sub-*/nirs/`: 92 continuous Artinis Brite SNIRF recordings (48 NIRS channels, ~25 Hz) with BIDS sidecars (`*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_events.json`).

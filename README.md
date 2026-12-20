# Frontal Hemodynamic Responses and Inter-Brain Synchrony During Shared Exposure to Differing Naturalistic Stimuli

Source: doi:10.5281/zenodo.24202317 (CC-BY-4.0). Authors as listed by the Zenodo record: Xusheng Fang, Shane O'Mara.
Related publication: https://doi.org/10.64898/2026.11.17.767060

This is a BIDS-NIRS conversion of 92 recording file(s) from 92 participant label(s).
Subject, task and run labels are derived from the upstream file names; see participants.json for what each column means and how much the source documents it.

## What was changed
- Signal arrays, time vectors, wavelengths and optode positions are copied unchanged from the source files.
- SNIRF metaDataTags were reduced to subject ID, units, measurement date/time and device tags; measurement date and time are removed (written as 'unknown'; scans.tsv acq_time n/a). Removed tags: DPF, DeviceFW, DeviceID, DeviceManufacturer, ExportDate, ExportTime, RecordingApp, SampleRate.
- Upstream file names, which in some releases contain personal names, are replaced by BIDS names.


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

- Licence recorded for this deposit: CC-BY-4.0. - Ethics approvals recorded in dataset_description.json: The study involving human participants was reviewed and approved by the Research Ethics Committee of the School of Psychology at Trinity College Dublin (REAMs No. 5291; approval letter dated 19 January 2026). The study was conducted in accordance with applicable institutional and national ethical requirements. All participants provided written informed consent prior to participation..

## At a glance

- 92 participant(s); 92 SNIRF recording(s); task(s): coviewing; device (sidecar): Artinis Brite; sampling 25.000057220458984 Hz (conversion is signal-identical; details in the dataset metadata).

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: dataset overview, conversion notes, citation, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: CC-BY-4.0 license text.
- `participants.tsv` / `participants.json`: participant table (92 participants with dyad, group, device_serial, and order_code metadata).
- `sub-*/sub-*_scans.tsv` and `sub-*/nirs/`: 92 continuous Artinis Brite SNIRF recordings (48 NIRS channels, ~25 Hz) with BIDS sidecars (`*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_events.json`).

[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001345-blue)](https://doi.org/10.82901/nemar.nm001345)

# A simultaneous electroencephalography, electrocardiography, and RGB video dataset of yoga practicioners during concentration and mind wandering tasks (volume 7)

## What this dataset is

BIDS (raw) EEG dataset: A simultaneous electroencephalography, electrocardiography, and RGB video dataset of yoga practicioners during concentration and mind wandering tasks (volume 7). This deposit contains 2 participant(s); 4 EEG recording(s); task(s): rec001, rec002, rec003. Source record: https://zenodo.org/doi/10.5281/zenodo.15438513.
This BIDS dataset contains 4 recordings (4 BrainVision) from 2 subject labels, 3.1 h of data in total (measured from the file headers).


## Citation and contact

Kashevnik, Alexey, Glekler, Eduard, Nekrasova, Elena, Brak, Ivan, Shoshina, Irina. "A simultaneous electroencephalography, electrocardiography, and RGB video dataset of yoga practicioners during concentration and mind wandering tasks (volume 7)". https://zenodo.org/doi/10.5281/zenodo.15438513. This deposit packages that release into BIDS format.

## Source
Upstream record: A simultaneous electroencephalography, electrocardiography, and RGB video dataset of yoga practicioners during concentration and mind wandering tasks (volume 7), https://doi.org/10.5281/zenodo.15438513 (version 1, CC-BY-4.0)
Associated data descriptor publication: https://doi.org/10.1038/s41597-026-07209-z (Kashevnik et al., Scientific Data 13:850, 2026), retrieved 2026-12-06.
Participant count: this Zenodo release (volume 7) contains 2 of the 49 participants from the full study described in Kashevnik et al. (Scientific Data 2026, doi:10.1038/s41597-026-07209-z); each subject directory maps 1:1 to a participant in volume 7.

## What was converted
- Every EEG/physiological recording in BrainVision format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- BrainVision files (header, marker and data file) are copied apart from file renaming and the references between the three files (anonymisation edits, if any were made, are listed below); the markers are also listed in `events.tsv`.

- Anonymisation edit in BrainVision marker files: the acquisition date/time field of the `New Segment` marker is set to `19000101000000000000` in 4 of the 4 .vmrk files (the NEMAR identifier sanitiser replaces the recording date); marker positions, types and descriptions are unchanged.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: everything in the 1 upstream archive(s) other than the recording files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

In 8 BrainVision header/marker file(s) the upstream record names a data or marker file that is not in the deposit (the files carry a different name); the text reference was pointed at the file of the same name stem. No signal byte was changed.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 2048.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json (from Kashevnik et al., Scientific Data 2026, doi:10.1038/s41597-026-07209-z): Approved by the St. Petersburg Federal Research Center of the Russian Academy of Sciences ethics committee (protocol 7 from 26.06.2025), with informed consent for participation and anonymized open data sharing obtained from each participant.

## At a glance

- 2 participant(s); 4 EEG recording(s); task(s): rec001, rec002, rec003; device (sidecar): Brain Products; sampling 2048.0 Hz (raw recordings packaged into BIDS; details in Conversion above).

## Ethics

From Kashevnik et al. (2026, Scientific Data 13:850, doi:10.1038/s41597-026-07209-z): The St. Petersburg Federal Research Center of the Russian Academy of Sciences ethics committee provided ethical approval for the experiments and data capturing, including confirmation that informed consent for participation and data sharing was obtained from each participant (protocol 7 from 26.06.2025).

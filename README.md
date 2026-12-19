[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001223-blue)](https://doi.org/10.82901/nemar.nm001223)

# EEGFaceSem: An EEG Benchmark with Paired Generative Latents for Semantic Visual Modeling

## What this dataset is

BIDS (raw) EEG dataset: EEGFaceSem: An EEG Benchmark with Paired Generative Latents for Semantic Visual Modeling. This deposit contains 30 participant(s); 30 EEG recording(s); task(s): faceclassification. Source record: https://huggingface.co/datasets/yefllower/EEGFaceSem/tree/7b23c54e2dcfd96982418ec5621830deeb15659b (commit `7b23c54e2dcfd96982418ec5621830deeb15659b`).

## Scope and conversion

Converted all 30 raw BrainVision EEG recordings (`data/raw/01.vhdr` through `data/raw/30.vhdr`) from https://huggingface.co/datasets/yefllower/EEGFaceSem/tree/7b23c54e2dcfd96982418ec5621830deeb15659b (commit `7b23c54e2dcfd96982418ec5621830deeb15659b`) to BIDS BrainVision (`DatasetType`: `raw`) using MNE-BIDS (`0.20.0`) without filtering, downsampling, or altering signal values. Sidecar sampling frequency: 1000.0 Hz (32 Ag/AgCl 10-20 EEG channels plus HEOG and VEOG = 34 channels, QuickAmp USB amplifier). Recording start dates in `.vmrk` `New Segment` markers were cleared (`acq_time = n/a` in `*_scans.tsv`) for de-identification. Per arXiv:2611.10781 Section 3.1, 31 healthy volunteers were recruited and 1 withdrew before completion, yielding N = 30 participants. Upstream preprocessed epoch derivatives (`data/processed/*-epo.fif`), pickled metadata (`*.pkl`), model checkpoints (`*.ckpt`), and benchmark scripts were excluded.

## Label provenance and events

Task label `faceclassification` reflects the rapid serial visual presentation (RSVP) face semantic classification paradigm across 8 semantic categories (female, male, blond, darkhaired, smiles, nosmile, old, young; arXiv:2611.10781 Section 3.4). `*_events.tsv` preserves raw BrainVision trigger markers; `*_events.json` and `code/events_code_table.json` document `Stimulus/S201..S204` and `Stimulus/S223..S232` from `EEGFaceSem/preprocess.py`, while undocumented codes are labeled `"not documented upstream"`.

## Citation and contact

Jun Ma, Michiel M. Spapé, Keith M. Davis III, Tuukka Ruotsalo. "EEGFaceSem: An EEG Benchmark with Paired Generative Latents for Semantic Visual Modeling". https://huggingface.co/datasets/yefllower/EEGFaceSem/tree/7b23c54e2dcfd96982418ec5621830deeb15659b (doi:10.48550/arXiv.2611.10781). This deposit is a lossless BIDS conversion of the raw EEG files in that release.

References
----------
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Höchenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896). https://doi.org/10.21105/joss.01896

Pernet, C. R., Appelhoff, S., Gorgolewski, K. J., Flandin, G., Phillips, C., Delorme, A., Oostenveld, R. (2019). EEG-BIDS, an extension to the brain imaging data structure for electroencephalography. Scientific Data, 6, 103. https://doi.org/10.1038/s41597-019-0104-8

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the dataset licence stated on the upstream HuggingFace repository; benchmark code is Apache-2.0 and is not included).
- Ethics approvals recorded in dataset_description.json: Informed consent was obtained from all participants in accordance with the ethical principles for medical research involving human subjects outlined in the Declaration of Helsinki. Participants were compensated for their time with vouchers for local cinema. The study was approved by the ethical committee of the University of Helsinki. (doi:10.48550/arXiv.2611.10781, Section 3.1)

## At a glance

- 30 participant(s); 30 EEG recording(s); task(s): faceclassification; device: BrainProducts QuickAmp USB; sampling 1000.0 Hz; total measured duration 32.6 hours.

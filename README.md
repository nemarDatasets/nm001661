[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001661-blue)](https://doi.org/10.82901/nemar.nm001661)

Raw surface EMG subset of KIMHu: 40 continuous recordings from 20 participants performing two upper-limb exercises, converted from the V2 ScienceDB release to BDF.

# KIMHu: A Kinematic, Imaging and electroMyography dataset for Human muscular manipulation index prediction

Source: KIMHu: A Kinematic, Imaging and electroMyography dataset for Human muscular manipulation index prediction
DOI: https://doi.org/10.57760/sciencedb.01902
Pinned release: https://www.scidb.cn/en/detail?dataSetId=2f68a8f8377b41aba79ce53104dc3ca6&version=V2
License: CC0 1.0 Universal (CC0-1.0).

All 40 upstream *_emg_data.mat files are represented. Each source participant contributes one task-frontal recording (T1, the frontal-plane sequence in Figure 2) and one task-transverse recording (T2, the transverse-plane sequence). The source paper explicitly identifies the same participant across these tests. Participant labels are anonymized; no identity map or demographic values are included. The participant table retains empty age, sex, hand, weight and height columns, all marked n/a.

Each recording contains four surface EMG channels: ECU (Extensor Carpi Ulnaris), FCU (Flexor Carpi Ulnaris), BB (Biceps Branchii; source channel spelling Bicep Branchii), and DM (Deltoideus Medius). Acquisition and deposited sampling rate are 1500 Hz, verified from each MAT samplingRate field. Source channelNames explicitly specify uV; their exact muscle and laterality labels are retained in channels.tsv descriptions. The conversion passes volt-scaled samples to the BDF exporter, which stores microvolts. Hardware is the Noraxon Mini DTS. Channel units match the BDF header microvolt units; acquisition filter cutoffs are not documented in the deposited MAT fields and are marked n/a. No digital filtering, re-referencing or resampling was applied during conversion. BDF export quantizes samples to 24-bit values. Total retained source duration is 6511.320000 seconds; total BDF header duration is 6531.000000 seconds (1.814166667 hours). BDF export adds 19.680000 seconds of end padding across the collection.

Two files end in all-channel NaN padding: GIB18_T2_emg_data.mat has 248940 trailing samples and I03_T1_emg_data.mat has 13500 trailing samples. Only their contiguous finite prefixes are converted; no missing signal is interpolated or filled. Events beyond those retained prefixes are omitted. Marker timestamps and markerNames are preserved as events where present. One source file (GIB16_T2_emg_data.mat) has no Markers or markerNames fields, so no source marker events are available for it. The source describes a synchronization switch; its auxiliary waveform is omitted, as are the redundant time vector and Begin/Pause activity bounds. Event meanings beyond the source names are not inferred. The root events.json documents all event columns: Marker and Phase are the source names, while values 1 and 2 respectively are converter-assigned event IDs, not upstream condition codes.

Scope exclusions: the other 282 source distribution entries (RGB/depth images and archives, skeleton tracking, performance-index tables/plots, summaries, and supporting information) are not converted. The original MATLAB containers and source documents are not included in this BIDS tree. This is an EMG subset, not a copy of the multimodal release. No audio, images, anthropometric tables, free-text participant notes or original acquisition dates are included.

Ethics statement, verbatim from the dataset paper (10.1038/s41597-023-02031-3):
The study was conducted in accordance with the Declaration of Helsinki, and approved by the Ethics Committee of University of Alicante (protocol code UA-2021-06-21-01, approved on 29 June 2021.

Quality control: derivatives/neuralreport/ contains the generated light-tier NeuralReport summary and self-contained HTML report. These reports describe the converted EMG subset.

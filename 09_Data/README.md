# EEG data

> Back to the [project README](../README.md).

Recordings of one forehead EEG channel made with the circuit of this project (2 December 2026).

| Item | What is inside |
|---|---|
| [`raw_recordings`](raw_recordings) | CSV files with the columns `timestamp_iso`, `raw` (ADC value), `voltage` (V) |
| [`processed`](processed) | `features.csv`: one row per window with band powers, ratios, entropy, Hjorth values, quality and label |
| [`labels_template.csv`](labels_template.csv) | Empty example to add your own labels: `recording`, `start_s`, `end_s`, `label` |

**Note:** the recordings have no ground-truth labels. The labels in `features.csv` are pseudo-labels from clustering, so accuracy is not a clinical number.

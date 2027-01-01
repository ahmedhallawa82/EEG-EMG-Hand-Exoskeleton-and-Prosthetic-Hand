# MATLAB programs

> Back to the [project README](../README.md).

One program for each case and signal (4 in total). Each runs in MATLAB or GNU Octave and writes its figures and numbers to `results`. They were run in GNU Octave.

| Item | What is inside |
|---|---|
| [`Case1_Hand_Exoskeleton`](Case1_Hand_Exoskeleton) | Case 1: hand exoskeleton for a weak hand |
| [`Case2_Prosthetic_Hand`](Case2_Prosthetic_Hand) | Case 2: prosthetic hand for a forearm amputation |

| Program | What it does |
|---|---|
| `EEG/*_eeg.m` | Loads recordings, extracts features, finds the state, runs the closed loop and the safety test |
| `EMG/*_emg.m` | Builds a simulated EMG signal, detects close and open, runs the closed loop, the safety test and the EEG + EMG fusion |

Open one `.m` file and press **Run**. A PDF copy of the code is beside every program.

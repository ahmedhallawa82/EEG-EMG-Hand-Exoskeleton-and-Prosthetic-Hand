# OpenSim muscle models

> Back to the [project README](../README.md).

Muscle and joint simulations for each case and signal, made for the OpenSim program.

| Item | What is inside |
|---|---|
| [`Case1_Hand_Exoskeleton`](Case1_Hand_Exoskeleton) | Case 1: hand exoskeleton for a weak hand |
| [`Case2_Prosthetic_Hand`](Case2_Prosthetic_Hand) | Case 2: prosthetic hand for a forearm amputation |

Each `EEG` and `EMG` folder holds `Model` (`.osim`), `Input_Data` (commands from the closed-loop run), `Results` (motion `.mot`, numbers, images) and a PDF that explains the steps.

Open the `.osim` model in OpenSim, then load the `.mot` motion of the same folder. The models are simplified and not validated against a person.

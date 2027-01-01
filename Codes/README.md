# Board programs

> Back to the [project README](../README.md).

Arduino and ESP32 programs, one complete file for each case and signal.

| Item | What is inside |
|---|---|
| [`Case1_Hand_Exoskeleton`](Case1_Hand_Exoskeleton) | Case 1: hand exoskeleton for a weak hand |
| [`Case2_Prosthetic_Hand`](Case2_Prosthetic_Hand) | Case 2: prosthetic hand for a forearm amputation |
| [`Other_Boards`](Other_Boards) | `Any_Board_Signals.ino`: any other board sends the signals to the computer |
| [`Test_on_PC`](Test_on_PC) | The same programs compiled on a computer with simulated hands: `python -m pytest Codes/Test_on_PC -q` (needs `g++`) |

How to connect and install: [Boards guide](../Documentation_MD/BOARDS_GUIDE.md). The programs were tested on a computer and in emulators, not on a real board.

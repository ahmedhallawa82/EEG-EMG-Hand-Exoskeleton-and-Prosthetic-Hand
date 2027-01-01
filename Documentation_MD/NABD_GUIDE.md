# Nabd, the assistant inside the program

> Back to the [project README](../README.md) · [Documentation](00_INDEX.md)

*Nabd* (نبض) is Arabic for *pulse*. It is the assistant built into `Application.exe`: you write or press what you want, and it explains the project, opens the right page, or carries out the command. It works **without internet**, and nothing you type leaves the computer.

## The idea

The program has two devices, two signals, twelve kinds of boards and many pages. A new user does not know where to start. Nabd turns that into a short conversation:

1. **Which device?** Hand exoskeleton (Case 1) or prosthetic hand (Case 2).
2. **Which board?** ESP32, Arduino and others, or no board at all.
3. **Go.** Nabd opens the page, waits for the cable or starts the demo, and shows buttons for the next step.

At any moment you can ask a question or give a short command. The button **Ask Nabd** (the pulse line) is on every page.

<p align="center"><img src="../Images/11_Application/33_Nabd_Greeting.png" alt="Nabd greets and offers the two devices." width="32%"> <img src="../Images/11_Application/34_Nabd_How.png" alt="Nabd explains how the program works." width="32%"> <img src="../Images/11_Application/35_Nabd_Board_Not_Found.png" alt="Nabd helps when the board is not found." width="32%"></p>

## A session, step by step

**1. "open case two", then "demo".** Nabd opens the prosthetic hand and starts the demonstration; the 3D hand moves by itself.

<p align="center"><img src="../Images/11_Application/32_Nabd_Demo.png" alt="The demonstration started by Nabd." width="860"></p>

**2. "I have an Arduino Uno".** Nabd selects that board on the page *Boards* and waits for the USB cable. The program then installs the code and connects by itself.

<p align="center"><img src="../Images/11_Application/31_Nabd_Board.png" alt="Nabd selects the board and opens the page Boards." width="860"></p>

**3. Arabic, and a question it cannot answer.** Typing `عربي` changes the language of the whole program. When Nabd does not understand a sentence, it says so and shows what it can do; it does not guess an answer.

<p align="center"><img src="../Images/11_Application/37_Nabd_Arabic.png" alt="Nabd answering in Arabic." width="40%"> <img src="../Images/11_Application/36_Nabd_Says_Unknown.png" alt="Nabd says that it does not know." width="40%"></p>

## What you can say

| Group | Examples (English or Arabic) |
|---|---|
| Open a device | `open case one`, `the prosthetic hand`, `عايز الكيس الاولى` |
| Boards | `I have an Arduino Uno`, `ESP32`, `without a board`, `the board is not found` |
| Run | `start`, `pause`, `resume`, `stop`, `reset`, `demo`, `emergency stop` |
| Hand settings | `faster`, `slower`, `speed 60`, `stronger`, `weaker`, `set it for me`, `default settings` |
| Signal | `use EEG`, `use EMG`, `use both signals` |
| Files | `make a pdf report`, `export all`, `open the folder` |
| Screen | `presentation mode`, `open the boards page`, `show the figures`, `arabic`, `english` |
| Questions | `how does it work`, `explain case 2`, `what is EEG`, `why two signals`, `is it safe`, `what is real`, `what AI do you use`, `how accurate is it`, `who made this` |

Answers are written in the language the program is set to.

## How it works inside

```
your sentence
  → cleaning (one spelling for Arabic letters, lower case)
  → groups of 2 to 4 letters and whole words, weighted by rarity (TF-IDF)
  → softmax regression over 47 topics → topic + certainty
  → rules: name of a board, a number such as "speed 60", certainty below 0.18 = "I do not know"
  → the program carries out the command
  → fixed answer written for this project + buttons for the next step
```

| Property | Value |
|---|---|
| Topics and commands | 47 |
| Training sentences | 930, Arabic and English |
| Letter groups used | 6,378 |
| Right topic on sentences it had not seen (5-fold cross-validation) | 64 % |
| Size | one small file, [`assistant.npz`](../08_GUI/software/models/assistant.npz) |
| Needs | only NumPy; no internet, no graphics card |

**Why groups of letters and not whole words?** A spelling mistake or a different Arabic ending changes the word but keeps most of its letter groups.

**Why fixed answers and no large language model?** Nabd controls a device and explains a medical idea. A fixed text cannot invent a claim, the program stays one file, and it runs on any laptop.

**Limits.** It understands short sentences about this program only. The 64 % is measured on the training list, not on real users. It is not a medical adviser.

## Add a topic and train again

1. Open [`assistant.py`](../08_GUI/software/eegbio/assistant.py) and add one entry to `INTENTS`: example sentences, English answer, Arabic answer, buttons.
2. A command also needs its action in `command()` of [`start_application.py`](../08_GUI/start_application.py).
3. Train: `cd 08_GUI/software` and `python -m eegbio.assistant` (needs scikit-learn).
4. Test: `python -m pytest 08_GUI/tests/test_assistant.py`.

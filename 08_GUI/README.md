# Application source

> Back to the [project README](../README.md).

Source code of `Application.exe`: Python 3.10+, PyQt5.

| Item | What is inside |
|---|---|
| [`start_application.py`](start_application.py) | The window: pages, buttons, Nabd, exports |
| [`software`](software) | Package `eegbio` (signals, states, safety supervisor, simulation, boards, 3D view, reports, assistant), the three trained models, the board firmware and the 3D meshes |
| [`tests`](tests) | Unit tests: `python -m pytest 08_GUI/tests -q` |
| [`cad_frames`](cad_frames) | Animation pictures of both devices |
| [`icons`](icons) | Application icon |
| [`build`](build) | Script that builds `Application.exe` |

Start from the source:

```bash
pip install -r 08_GUI/software/requirements.txt
python 08_GUI/start_application.py
```

See also the [application guide](../Documentation_MD/APPLICATION_GUIDE.md) and the [Nabd guide](../Documentation_MD/NABD_GUIDE.md).

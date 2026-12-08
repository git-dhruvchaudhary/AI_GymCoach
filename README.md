# AI Gym Coach v2

**A webcam-powered workout coach you can run locally.**

AI Gym Coach v2 uses computer vision to analyze movement from a live webcam feed during workouts. The project includes a landing page and a Streamlit app that handles the workout session.

## What it does

- Streams webcam video into the app using `streamlit-webrtc`.
- Runs movement detection during a workout session.
- Includes a standalone landing page built with HTML and CSS.

## Project structure

| Path | Purpose |
| --- | --- |
| [`LandingPage/`](LandingPage/) | Project landing page |
| [`MainApp/main.py`](MainApp/main.py) | Streamlit entry point |
| [`MainApp/detectors/`](MainApp/detectors/) | Movement detection code |
| [`MainApp/ml_models/`](MainApp/ml_models/) | Model files used by the app |
| [`MainApp/pages/`](MainApp/pages/) | Additional Streamlit pages |
| [`MainApp/requirements.txt`](MainApp/requirements.txt) | Python dependencies |

## Run locally on Windows

You’ll need **Python 3.12** and a webcam. Clone or download this repository, open a PowerShell terminal in the project root, and run:

```powershell
cd MainApp
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run main.py
```

Open [localhost:8501](http://localhost:8501) and allow camera access when prompted. Keep the terminal open while you use the app.

To view the landing page, open [`LandingPage/index.html`](LandingPage/index.html) in your browser.

## Troubleshooting

**Streamlit asks for PyArrow even though it’s installed.** Check that both NumPy and PyArrow import from the virtual environment that runs Streamlit:

```powershell
.\.venv\Scripts\python.exe -c "import numpy, pyarrow; print(numpy.__version__, pyarrow.__version__)"
```

The local setup uses NumPy `1.26.4` with PyArrow `19.0.1`. If you changed dependencies, reinstall from `requirements.txt` and restart Streamlit.

**The webcam doesn’t start.** Check the browser’s camera permissions for `localhost` and close any other app using the camera.

## Author

Built by **Dhruv Chaudhary**.

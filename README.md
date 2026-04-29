# FakeSpot — Streamlit Frontend

A [Streamlit](https://streamlit.io/) web application that lets users upload a face image and get an instant prediction on whether it is **real or AI-generated (fake)**, powered by the FakeSpot ML backend API.

---

## Overview

The app provides a simple upload form. Once the user submits an image, it is sent to the FakeSpot prediction API. The response is displayed with a label (`real` or `fake`) and a confidence probability. For fake images, the API may return a Grad-CAM visualization overlaid on the image.

```
User uploads image → POST to /Predict API → Display label + probability (+ Grad-CAM if fake)
```

**Backend API:** `https://fake-spots-image-prod-853522169535.europe-west1.run.app/Predict`

---

## Project Structure

```
fake_spots2-main/
├── app/
│   ├── app.py                   # Streamlit application
│   └── .streamlit/
│       └── config.toml          # Streamlit configuration
├── requirements.txt             # Python dependencies
├── Makefile                     # Developer shortcuts
└── .python-version              # Python 3.12.9 (pyenv)
```

---

## Requirements

- Python **3.12.9** (managed via `pyenv`)

---

## Local Setup

### 1. Create and activate the virtual environment

```bash
make set_env
```

This creates a `pyenv` virtualenv named `fake_spots_env` and pins it locally.

### 2. Install dependencies

```bash
make set_reqs
```

---

## Running the App

```bash
streamlit run app/app.py
```

The app will open in your browser at `http://localhost:8501`.

---

## How to Use

1. Open the app in your browser.
2. Click **"Choose an image to upload"** and select a `.jpg`, `.jpeg`, or `.png` file containing a face.
3. Click **"Make Prediction"**.
4. The app displays:
   - **Image Status** — whether the image is `real` or `fake`
   - **Probability** — the model's confidence score

For images classified as **fake**, the API may return a Grad-CAM heatmap image highlighting the regions that influenced the prediction. This is displayed below the prediction result.

---

## API Response Handling

The app handles two response formats from the backend:

| Content-Type | Meaning | What's shown |
|---|---|---|
| `application/json` | Image is real (or no Grad-CAM) | Label + probability text |
| `image/png` | Image is fake, Grad-CAM available | Label + probability + heatmap image |

Prediction and probability for PNG responses are read from the response headers (`x-prediction`, `x-probability`). The displayed image is scaled to 70% of its original size.

---

## Dependencies

| Package | Version |
|---|---|
| `streamlit` | 1.51.0 |
| `requests` | latest |
| `numpy` | 1.26.4 |
| `pandas` | 2.2.3 |
| `pillow` | 11.1.0 |

---

## Makefile Commands

| Command | Description |
|---|---|
| `make set_env` | Create and pin the pyenv virtualenv |
| `make set_reqs` | Install Python dependencies |
| `make reinstall_package` | Reinstall the local package in editable mode |
| `make run_tests` | Run the test suite |
| `make deploy` | Build, push, and deploy to Google Cloud Run |

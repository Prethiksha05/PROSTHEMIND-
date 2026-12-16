<<<<<<< HEAD
# hypernova
=======
# PROSTHEMIND+

**An AI-assisted prosthetic support and rehabilitation prototype**

PROSTHEMIND+ explores the use of computer vision, adaptive motion control, object/material context, and feedback interfaces in prosthetic interaction and rehabilitation.

> **Project status:** Educational/research prototype. This repository contains experimental modules and simulated inputs. It is not a clinically validated medical device and must not be used to control a real prosthesis or make medical decisions.

## Key features

- **Environment detection:** Uses camera images, Canny edge detection, and Hough-line analysis to classify scenes as `FLAT`, `STAIRS`, or `OBSTACLE`.
- **Adaptive motion control:** Uses an LSTM model and a gain-based controller to smooth predicted joint commands.
- **2D limb visualization:** Displays a shoulder–elbow–wrist–hand representation alongside the camera feed.
- **Touch-to-sense insights:** Includes object/material mappings, handling recommendations, and feedback-related logic.
- **Rehabilitation interface:** Includes HTML pages for landing, home, context, motion, touch feedback, and rehabilitation.
- **Granite integration experiment:** Includes a client for sending contextual questions to IBM Watson Assistant.

## Repository structure

```text
hypernova-main/
├── README.md
├── detect_context.py
├── touch to sense.py
└── final/
    ├── adaptive_controller.py
    ├── context_detector.py
    ├── detect_context.py
    ├── environment_detector.py
    ├── granite_rag.py
    ├── main_adaptive_loop.py
    ├── motion_model.py
    ├── touch_to_sense.py
    ├── visualization.py
    ├── landing.html
    ├── home.html
    ├── context.html
    ├── motion.html
    ├── touch.html
    ├── rehab.html
    └── prostheminds+ cursor.html
```

## Technology stack

| Area | Technologies |
|---|---|
| Programming | Python, HTML, CSS, JavaScript |
| Computer vision | OpenCV, Ultralytics YOLO |
| Machine learning | PyTorch, LSTM |
| Numerical processing | NumPy |
| Visualization | Matplotlib, OpenCV |
| Optional feedback/audio | Pygame |
| Contextual AI experiment | IBM Watson Assistant API / Granite integration |

## Setup

### 1. Clone or extract the project

```bash
git clone https://github.com/Prethiksha05/PROSTHEMIND-.git
cd PROSTHEMIND-
```

Or extract the downloaded ZIP and open a terminal in the `hypernova-main` folder.

### 2. Create a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

For the adaptive camera/motion prototype:

```bash
pip install numpy opencv-python torch ultralytics
```

Optional dependencies for other modules:

```bash
pip install pygame matplotlib requests
```

Or install the combined set:

```bash
pip install numpy opencv-python torch ultralytics pygame matplotlib requests
```

## Run the project

Run commands from the repository root.

### Adaptive context and limb visualization

```bash
python final/main_adaptive_loop.py
```

The script opens the default webcam and displays the camera feed beside a 2D limb visualization. Press **q** in the OpenCV window to stop. The first YOLO package run may download the `yolov8n.pt` weights file.

**Prototype note:** The current adaptive loop generates random sensor samples as placeholder input. It does not yet read physical prosthetic sensors or load a trained motion-model checkpoint.

### Touch-to-sense module

```bash
python final/touch_to_sense.py
```

This module contains object/material insight and feedback-related logic. Camera access and the relevant installed optional packages are needed for the associated features.

### Browser interface

Open `final/landing.html` in a modern browser. The included HTML pages are frontend prototypes; this repository does not currently provide a complete web backend or database service.

### Rehabilitation chart

```bash
python final/visualization.py
```

This displays a sample mobility-progress chart using demonstration data.

## Main modules

| File | Description |
|---|---|
| `final/main_adaptive_loop.py` | Webcam-based context classification, LSTM inference, adaptive gain update, and 2D limb visualization. |
| `final/motion_model.py` | Defines an LSTM that maps a sequence of sensor readings to three output values. |
| `final/adaptive_controller.py` | Smooths motion commands and applies context-specific adjustments. |
| `final/environment_detector.py` | Camera/YOLO and image-processing based environment detection implementation. |
| `final/context_detector.py` | Simple simulated terrain/context classifier. |
| `final/touch_to_sense.py` | Object/material information, handling suggestions, and feedback-related functionality. |
| `final/granite_rag.py` | IBM Watson Assistant request client for contextual responses. |
| `final/visualization.py` | Plots example rehabilitation and mobility metrics. |

## IBM Watson / Granite configuration and security

Never commit API keys, passwords, tokens, or private service URLs to GitHub. Configure credentials through environment variables or a local `.env` file excluded from version control. For example:

```python
import os

API_KEY = os.getenv("IBM_WATSON_API_KEY")
ASSISTANT_URL = os.getenv("IBM_WATSON_ASSISTANT_URL")
ASSISTANT_ID = os.getenv("IBM_WATSON_ASSISTANT_ID")
```

Set these variables in your environment before running code that calls the IBM service.

**Before publishing:** Inspect `final/granite_rag.py` and remove any embedded credentials. A credential appears to be hard-coded in the supplied project file. If it is a real IBM Cloud API key and has been shared or committed, revoke/rotate it in IBM Cloud immediately. Removing it from the latest version does not remove it from Git history.

## Current limitations and future improvements

- Replace generated random sensor samples with real, calibrated sensor data.
- Train and validate the LSTM model, then load its trained checkpoint for inference.
- Improve environment classification and test it under varied lighting, camera angles, and environments.
- Add a documented dataset and repeatable model-training pipeline.
- Connect the browser interface to a secure backend if live data and persistence are required.
- Configure and test the IBM Assistant integration against the intended service and assistant.
- Complete hardware integration, calibration, independent safety controls, and appropriate clinical and engineering validation before any assistive deployment.

## Safety notice

This is an educational/research prototype. Its classifications, predictions, grip suggestions, and feedback indicators are not medical advice or safety guarantees. Do not connect it to a person or powered prosthetic hardware without qualified engineering and clinical oversight, independent safety mechanisms, and appropriate validation.

## Contributing

Contributions and suggestions are welcome. Please include a description of the change, setup/dependency updates, test steps, and any hardware, model, or API requirements.

## License

No license file was present in the supplied repository. Add a `LICENSE` file before describing the project as open source.
>>>>>>> a80147596e7d441c81a51fbdf18482d17a947af2

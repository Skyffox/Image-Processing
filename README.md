# Image Processing

Lab exercises for the *Beeldbewerken* (Image Processing) course from 2019, written as Jupyter notebooks. Each notebook combines the theory, a Python implementation and the
resulting images.

## Requirements

- Python 3.13 (the version the notebooks were tested with)
- The packages in `requirements.txt`: NumPy, SciPy, Matplotlib, scikit-learn, scikit-image,
  OpenCV, imageio (with ffmpeg) and JupyterLab
- Tkinter, only for the animation at the end of the pinhole camera notebook. It is included in
  the standard Python installer for Windows.

## How to run

Run these commands in PowerShell, from the folder that contains this README.

1. Create a virtual environment and install the packages:

   ```powershell
   py -3.13 -m venv .venv
   .\.venv\Scripts\python -m pip install -r requirements.txt
   ```

2. Start JupyterLab:

   ```powershell
   .\.venv\Scripts\python -m jupyterlab
   ```

3. Open a notebook and choose *Run > Run All Cells*.

The notebooks also work in VS Code with the Jupyter extension: open a notebook and select the
`.venv` environment as kernel.

Good to know:

- Each notebook loads its images from the `data/` folder next to it, so keep them together.
- Most notebooks finish within about a minute. Skin color detection and motion tracking can take a
  few minutes.
- The animation of the pinhole camera notebook opens in a separate window. If it does not show
  up, run the last cell again.

## Project layout

```text
.
├── Week 1/                 Histogram equalization and skin color detection
│   └── data/
│       ├── Equalization/   Photos for the histogram equalization
│       └── SkinColor/      Photos with ground truth masks (GroundT_*) for the skin detection
├── Week 2/                 Affine and perspective transforms
├── Week 3/                 Convolutions, Gaussian derivatives and Canny
├── Week 4/                 Image stitching
├── Week 5/                 Camera calibration
├── Week 6/                 Motion tracking
├── README.md
└── requirements.txt        Packages needed to run the notebooks
```

Every week folder contains its notebooks and a `data/` folder with the images or videos they use.

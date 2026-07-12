# Citrus Leaf Disease Detection — Prototype (Local / VS Code Setup)

This package lets you run the prototype notebook entirely on your own
machine in VS Code — no Colab, no Kaggle Notebooks.

## 1. Install prerequisites (one-time)

1. Install **Python 3.10+** if you don't have it: https://www.python.org/downloads/
   (On the Windows installer, tick **"Add python.exe to PATH"**.)
2. In VS Code, open the **Extensions** panel (left sidebar) and install:
   - **Python** (by Microsoft)
   - **Jupyter** (by Microsoft)

## 2. Open this folder in VS Code

`File → Open Folder...` → select this folder (the one containing
`citrus_disease_prototype.ipynb`).

## 3. Create a virtual environment and install packages

Open a terminal in VS Code (`` Terminal → New Terminal ``) and run:

**Windows (PowerShell):**
```powershell
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Mac / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## 4. Download the dataset

1. Go to the dataset page: https://www.kaggle.com/datasets/myprojectdictionary/citrus-leaf-disease-image
2. Click **Download**
3. Unzip it into a new folder named `data` inside this project folder, so

## 5. Open and run the notebook

1. Double-click `citrus_disease_prototype.ipynb` in VS Code's file explorer
2. In the top-right of the notebook, click **Select Kernel** → choose the
   `venv` you just created (it should show up as a Python environment)
3. Run all cells

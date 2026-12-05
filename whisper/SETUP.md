# Run the notebooks on your computer

The notebooks run on your computer's processor (CPU). No GPU, account or paid service is needed. The first setup
and the first model download need internet access. The recording is included in `data`.

## What you need

- VS Code with its **Python** and **Jupyter** extensions.
- A 64-bit Python **3.11, 3.12 or 3.13**.
- About 2 GB of free disk space for the libraries, and about 290 MB for the model. Notebook 3 also downloads
  Tiny (about 150 MB) and Small (about 970 MB).

## Set up once

1. In VS Code, choose **File > Open Folder** and open this folder.
2. Open the Command Palette (**Ctrl+Shift+P**, or **Cmd+Shift+P** on macOS) and run **Python: Create
   Environment**. Choose **Venv**, then your Python.
3. When VS Code asks which dependencies to install, tick **requirements.txt** and choose **OK**.

## Run a notebook

1. Open a notebook in the `notebooks` folder.
2. Choose **Select Kernel** (top right) and pick the `.venv` environment.
3. Run the cells in order, from the top. The first cell downloads Whisper Base (English) from Hugging Face on its
   first run and reuses that copy afterwards. No recording is uploaded.

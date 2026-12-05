# Run the notebooks on your computer

The notebooks run on your computer's processor (CPU). No GPU, account or paid service is needed. The first setup
and the first model download need internet access. The images are included in `data`.

## What you need

- VS Code with its **Python** and **Jupyter** extensions.
- A 64-bit Python **3.11, 3.12 or 3.13**.
- About 1.5 GB of free disk space for the libraries, and 605 MB for the model.

## Set up once

1. In VS Code, choose **File > Open Folder** and open this folder.
2. Open the Command Palette (**Ctrl+Shift+P**, or **Cmd+Shift+P** on macOS) and run **Python: Create
   Environment**. Choose **Venv**, then your Python.
3. When VS Code asks which dependencies to install, tick **requirements.txt** and choose **OK**.

## Run a notebook

1. Open a notebook in the `notebooks` folder.
2. Choose **Select Kernel** (top right) and pick the `.venv` environment.
3. Run the cells in order, from the top. Notebook 1 does not load the model. Notebooks 2 to 4 download CLIP
   ViT-B/32 from Hugging Face on their first run and reuse that copy afterwards. No image is uploaded.

Notebook 3 saves `caltech-predictions.csv` and notebook 4 saves `caltech-embeddings.npy`, beside the notebooks.

The notebooks need version 5 or later of the `transformers` library: the lines that read `pooler_output` from
the encoders depend on it.

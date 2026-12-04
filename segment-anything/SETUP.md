# Run the SAM tutorials on your computer

The notebooks run on your computer's processor (CPU). No GPU, account or paid service is needed. The first setup and the first model download need internet access. The example photographs are already included.

## What you need

- VS Code with its **Python** and **Jupyter** extensions.
- A 64-bit Python **3.11, 3.12 or 3.13**. If you do not have one, download the installer from [python.org/downloads](https://www.python.org/downloads/). To see which versions VS Code has found, open the Command Palette (**Ctrl+Shift+P**, or **Cmd+Shift+P** on macOS) and run **Python: Select Interpreter**: the list shows each installed Python with its version number.
- About 1 GB of free disk space for the libraries, and 184 MB for the model.

## Set up once

1. In VS Code, choose **File > Open Folder** and open the `segment-anything` folder.
2. Open the Command Palette (**Ctrl+Shift+P**, or **Cmd+Shift+P** on macOS) and run **Python: Create Environment**. Choose **Venv**, then your Python 3.11, 3.12 or 3.13.
3. When VS Code asks which dependencies to install, tick **requirements.txt** and choose **OK**. VS Code creates a `.venv` folder and installs the libraries into it. This takes several minutes.

## Run a notebook

1. Open a notebook in the `notebooks` folder, for example `02_select_an_object.ipynb`.
2. Choose **Select Kernel** (top right) and pick the `.venv` environment. The kernel is the Python process that runs the notebook's cells. If VS Code offers to install `ipykernel`, accept.
3. Run the cells in order, from the top. The first time the model cell runs, it downloads SAM 2.1 small from Hugging Face; later runs reuse that copy. Your photos are not uploaded.

Episodes 2 and 3 save their cut-outs as PNG files in the `notebooks` folder, beside the notebook. Episode 1 does not load the model.

## If something goes wrong

| Symptom | What to do |
|---|---|
| `No module named sam2` or `No module named torch` | Check that the kernel (top right) is the `.venv` environment. If it is, the libraries were not installed: delete the `.venv` folder in VS Code's Explorer and create the environment again, ticking **requirements.txt**. |
| The model cell is slow or the computer runs out of memory | Close the other notebooks, then restart the kernel (**Restart** in the notebook toolbar) and run the notebook again from the top. |
| A point selects the wrong object in your own photo | Read the position from the axes of your own photo; coordinates from another photo do not transfer. |

On Linux, the default PyTorch download also contains GPU libraries, so it is several gigabytes larger. The notebooks still run on the processor.

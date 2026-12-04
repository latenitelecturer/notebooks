# SAM and SAM 2: image segmentation on your computer

The notebooks and data for the LateNiteLecturer series of the same name: four episodes on the Segment Anything
Model (SAM) and SAM 2. The first episode covers the evidence behind the model: its data, its training and its
evaluation. The other three run SAM 2.1 small in Python on your own computer, with no GPU and no paid service. The videos are in [one playlist](https://www.youtube.com/playlist?list=PLfi72kDKgo10).

| Episode | Notebook | Video |
|---|---|---|
| 1. How SAM learns: data, training and evaluation | [`01_training_and_evaluation.ipynb`](notebooks/01_training_and_evaluation.ipynb) | [watch](https://youtu.be/HSagoLKYmxk) |
| 2. Select an object in Python and save a transparent PNG | [`02_select_an_object.ipynb`](notebooks/02_select_an_object.ipynb) | [watch](https://youtu.be/TWJ5VrsrbfE) |
| 3. Choose and refine a selection: candidates, points and a box | [`03_refine_a_selection.ipynb`](notebooks/03_refine_a_selection.ipynb) | [watch](https://youtu.be/8EMUnQYo5BU) |
| 4. Inside SAM and SAM 2: from pixels to masks | [`04_from_pixels_to_masks.ipynb`](notebooks/04_from_pixels_to_masks.ipynb) | [watch](https://youtu.be/1RUYSLP3nMc) |

**To follow an episode:** download this folder (the green *Code* button at the top of the repository, then
*Download ZIP*), open the `segment-anything` folder in VS Code and follow [SETUP.md](SETUP.md) once. Then open the
episode's notebook and run its cells in order, from the top. Episode 1 needs only NumPy and Matplotlib; episodes 2
to 4 download the model (184 MB) the first time they run.

## The data

`data/balloon.jpg` and `data/apples.jpg` are the two photographs the notebooks use; `data/balloon-reference.png` is
an outline of the balloon traced by hand for this series, used to measure one real IoU in notebook 2;
`data/paper-image-benchmarks.csv` holds four rows of published results from the SAM 2 paper. Credits and licences
are in [data/README.md](data/README.md).

## Sources

Kirillov, A., et al. (2023). *Segment Anything.* arXiv:2304.02643.
Ravi, N., et al. (2024). *SAM 2: Segment Anything in Images and Videos.* arXiv:2408.00714.
The authors' code and models: <https://github.com/facebookresearch/sam2>.

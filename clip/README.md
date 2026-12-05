# CLIP: connecting images and text, in Python on your computer

The notebooks and data for the LateNiteLecturer series of the same name: four parts on CLIP (Radford et al., 2021),
the model that connects images and text. The first part covers how the model was trained, with the contrastive loss
written in NumPy. The other three run CLIP ViT-B/32 in Python on your own computer, with no GPU and no paid
service. The videos are in [one playlist](https://www.youtube.com/playlist?list=PLZqzCAFD3Ljs).

| Part | Notebook | Video |
|---|---|---|
| 1. How CLIP was trained | [`01_how_clip_was_trained.ipynb`](notebooks/01_how_clip_was_trained.ipynb) | [watch](https://youtu.be/67oH20jBc9s) |
| 2. One image, several descriptions | [`02_one_image_several_descriptions.ipynb`](notebooks/02_one_image_several_descriptions.ipynb) | [watch](https://youtu.be/JrPsnOOExWM) |
| 3. Classification with no training | [`03_classification_with_no_training.ipynb`](notebooks/03_classification_with_no_training.ipynb) | [watch](https://youtu.be/FF1Li5MCFUY) |
| 4. Searching images with text | [`04_searching_images_with_text.ipynb`](notebooks/04_searching_images_with_text.ipynb) | [watch](https://youtu.be/f7ndVlX6a5c) |

**To follow a part:** download this repository (the green *Code* button at the top, then *Download ZIP*), open the
`clip` folder in VS Code and follow [SETUP.md](SETUP.md) once. Then open the part's notebook and run its cells in
order, from the top. Notebook 1 needs no model; notebooks 2 to 4 download the model (605 MB) the first time they
run.

## The data

`data/puffin.jpg` is the photograph of notebook 2. `data/caltech101/` holds 192 images, 12 from each of 16 classes
of Caltech-101, and `data/caltech-sample.csv` lists them with their labels; notebooks 3 and 4 use them. Credits and
licences are in [data/README.md](data/README.md).

## Sources

Radford, A., et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision.*
arXiv:2103.00020.
Li, F.-F., Andreeto, M., Ranzato, M. and Perona, P. (2022). *Caltech 101* [dataset]. CaltechDATA.
<https://doi.org/10.22002/D1.20086>. CC BY 4.0.
The model: <https://huggingface.co/openai/clip-vit-base-patch32>.

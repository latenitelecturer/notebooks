# Whisper: from speech to text, in Python on your computer

The notebooks and data for the LateNiteLecturer series of the same name: four parts on Whisper (Radford et al.,
2022), the model that turns speech into text. The first part covers what a recording is, how it becomes a log-mel
spectrogram, and how the model was trained. The other three run Whisper in Python on your own computer, with no GPU
and no paid service: one recording to text step by step, measuring a transcript with the word error rate, and long
recordings with timestamps. The videos are in [one playlist](https://www.youtube.com/playlist?list=PLRS1T3U2Abzw).

| Part | Notebook | Video |
|---|---|---|
| 1. How Whisper was trained | [`01_how_whisper_was_trained.ipynb`](notebooks/01_how_whisper_was_trained.ipynb) | [watch](https://youtu.be/EdCiSNKHm7A) |
| 2. One recording to text | [`02_one_recording_to_text.ipynb`](notebooks/02_one_recording_to_text.ipynb) | [watch](https://youtu.be/eeiBSZnoeQs) |
| 3. Measuring a transcript | [`03_measuring_a_transcript.ipynb`](notebooks/03_measuring_a_transcript.ipynb) | [watch](https://youtu.be/h1K0ZYUYs4M) |
| 4. Long recordings, timestamps and limits | [`04_long_recordings_timestamps_and_limits.ipynb`](notebooks/04_long_recordings_timestamps_and_limits.ipynb) | [watch](https://youtu.be/Wh7ANlHYw8s) |

**To follow a part:** download this repository (the green *Code* button at the top, then *Download ZIP*), open the
`whisper` folder in VS Code and follow [SETUP.md](SETUP.md) once. Then open the part's notebook and run its cells in
order, from the top. Notebook 1 needs no speech model for most of its cells; notebooks 2 and 4 download Whisper Base
(290 MB) the first time they run, and notebook 3 also downloads the Tiny and Small models.

## The data

`data/lecturer.wav` is the 12-second recording of notebooks 1 and 2. `data/speakers/` holds seven speakers of the
VCTK corpus and `data/clips.csv` lists the eight recordings of notebook 3 with the text of each. `data/long/` holds
the recording of 105 seconds that notebook 4 uses. Credits and licences are in [data/README.md](data/README.md).

## Sources

Radford, A., Kim, J. W., Xu, T., Brockman, G., McLeavey, C. and Sutskever, I. (2022). *Robust Speech Recognition
via Large-Scale Weak Supervision.* arXiv:2212.04356.
Yamagishi, J., Veaux, C. and MacDonald, K. (2019). *CSTR VCTK Corpus: English Multi-speaker Corpus for CSTR Voice
Cloning Toolkit (version 0.92)* [dataset]. University of Edinburgh. <https://doi.org/10.7488/ds/2645>. CC BY 4.0.
The model: <https://huggingface.co/openai/whisper-base.en>.

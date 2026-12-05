# Data and credits

| File | What it is | Source and rights |
|---|---|---|
| `lecturer.wav` | 11.88 seconds of the lecturer speaking, 24,000 samples a second, one channel | The lecturer's own recording, shared here by the lecturer for use with these notebooks |
| `lecturer.txt` | The words spoken in the recording | Written by the lecturer |
| `speakers/vctk-*.wav` (7 files) | Seven speakers each reading a few sentences, 20 to 25 seconds, 44,100 samples a second | Excerpts of the CSTR VCTK Corpus, version 0.92, by Junichi Yamagishi, Christophe Veaux and Kirsten MacDonald, University of Edinburgh, 2019. <https://doi.org/10.7488/ds/2645>. Licence: Creative Commons Attribution 4.0 |
| `speakers/vctk-*.txt` | For each speaker: the corpus's description (code, sex, age, accent, region) and the sentences read | Written for this series from the corpus's own files |
| `long/narration.wav` | 105.28 seconds: four paragraphs of narration, joined with 0.7 seconds of silence between them, 16,000 samples a second | Speech made with a model of the lecturer's voice (Chatterbox), from the narration of an earlier video of the channel. It is not a recording of the lecturer speaking. Shared here by the lecturer |
| `long/narration.txt`, `long/paragraphs.csv` | The text of the four paragraphs, and the second at which each begins and ends | Written by the lecturer; the times come from the lengths of the joined files |
| `clips.csv` | One row for each of the eight recordings: file, speaker, seconds, the text spoken | Written for this series |

Notebooks 1 and 2 use only `lecturer.wav`. The two pure tones of notebook 1 are made in the notebook. Notebook 3
uses all eight recordings. Notebook 4 uses `long/narration.wav`, and ten seconds each of silence and of noise made in
the notebook.

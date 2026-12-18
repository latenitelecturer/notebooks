# BotBanter: make two AI models argue

The notebook and prompts that go with the [BotBanter demo video](https://youtu.be/txwlg6-yYpg), in which AI robots debate a question
and an AI judge picks the winner.

| File | What it is |
|---|---|
| [`two_models_argue.ipynb`](two_models_argue.ipynb) | A short notebook for beginners: load two models and make them debate |
| [`prompts/`](prompts/) | The two text files the notebook uses as instructions for its models |
| [`PROMPTS.md`](PROMPTS.md) | Every prompt BotBanter gave its robots, fact checker and judge in the video |

**To run the notebook:**

1. Install [Ollama](https://ollama.com/download) and open it.
2. Download this repository (the green *Code* button on its front page, then *Download ZIP*) and unzip it.
3. Open the `bot-banter` folder in VS Code with the Jupyter extension, open the notebook and run its cells in order.

The notebook downloads its two models the first time, about 5 GB in total: `granite4.2:3b` from IBM and
`qwen3:4b-instruct` from Alibaba. They run on your own computer.

**About AI:** the debates in the video and the answers saved in the notebook were written by AI models. They can be wrong, so
check any fact before you use it.

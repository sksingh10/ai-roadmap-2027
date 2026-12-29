# Day 1: Setup and first look inside a model

- **Installed:** PyTorch 2.14.1 (CPU) and transformers 5.24.1, in Google Colab.
- **Model:** SmolLM2-135M, a small base model with about 134.5M parameters.
- **Ran:** tokenized a sentence and printed the top-5 next-token probabilities for several prompts, plus a 20-token greedy continuation.
- **Interesting output:** after "2 + 2 =", the top guess was a space token at 83%, not the digit "4". The model is confident about formatting, not the answer.

Notebook: `day01_setup.ipynb`. Notes: `notes/week01.md`.

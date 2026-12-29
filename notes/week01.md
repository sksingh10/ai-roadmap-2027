## Day 1: Setup and first look inside a model (Dec 22)

**Key ideas from the reading/video:**
- An LLM is built in stages: pretraining on large text, supervised fine-tuning (SFT) on example conversations, reinforcement learning or preference training, then deployment.
- A language model predicts one token at a time. It gives a probability to every token in its vocabulary and picks or samples from them.
- Tokenizers split text into subword pieces, so the model never sees whole words or letters directly.

**Build: what I did / what I saw:**
- Set up Colab with PyTorch 2.14.1 (CPU) and transformers 5.24.1.
- Stored a Hugging Face read token as a Colab secret, and confirmed it loads.
- Loaded SmolLM2-135M (base model, 134.5M parameters, vocabulary of 49,152 tokens).
- Tokenized "The capital of France is" into five tokens, with `Ġ` marking leading spaces.
- Checked the top-5 next-token probabilities for several prompts. For example, "2 + 2 =" gave a space token 83% and "4" was not in the top five.
- Generated 20 tokens from "Las Vegas is famous for" with greedy decoding.
- Full results and the code are in `day01_setup/day01_setup.ipynb`.

**Critical lens:**
An LLM does not look up facts or check them. It predicts the next token from patterns in its training text, so a fluent but wrong answer is simply a likely-looking sequence. In my tests, high probability often meant "likely formatting" rather than "correct answer": "2 + 2 =" was 83% sure of a space, and "How many r's are in the word strawberry?" put the correct "three" below "two". The model also showed no sign of doubt for a made-up country ("Freedonia") or for a 2026 product it couldn't know. So confidence in the output is not evidence that the output is true, and questions about facts, counting or arithmetic need checking against a source or code.

**Notes questions:**
1. Q: What are the three training stages, and what data does each use?
   A: Pretraining uses very large amounts of general text (web, books, code) and teaches next-token prediction, which gives a base model. Supervised fine-tuning uses curated examples of prompts and good responses, and teaches the assistant format. Reinforcement learning or preference training uses comparisons of better and worse answers, and improves helpfulness and safety. Deployment then serves the trained model to users.

2. Q: What is a base model vs. an instruct model?
   A: A base model only continues text, so given a question it may write more questions instead of answering. An instruct model has been through supervised fine-tuning and preference training, so it recognizes instructions and answers them in a chat format. The underlying knowledge is largely the same; the behaviour is what changes. SmolLM2-135M is the base version, and SmolLM2-135M-Instruct is the instruct version.

**Open questions / things to revisit:**
- Why do digits and spaces cause arithmetic failures? Revisit tokenization on Day 4.
- How does a model "remember" a conversation if it is stateless? Revisit on Days 12, 31 and 36.
- What is the difference between a transformer and a neural network in general? Revisit on Days 2, 6 and 8.

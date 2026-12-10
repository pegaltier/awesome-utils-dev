# LLM

## How LLMs work: summary of the Syntax video (CJ)

-   <https://youtu.be/YmLp8qe87A0>

### 1. Introduction: Shannon's prediction game (1950)

Claude Shannon showed his wife, Betty, passages of text with the next letter hidden and asked her to guess it. He was really measuring how predictable written language is. His finding: with enough context, the next letter is often almost certain, so language has deep statistical structure. More than 70 years later, LLMs do the same thing. They are statistical models that learn how words relate from huge amounts of text and predict the next token. Calling them "next-token predictors" is accurate, but it skips a lot of machinery. The video walks through that machinery from keystroke to streamed response, with working code at each step.

### 2. Chatbots before LLMs: rule-based systems

In 1950, Alan Turing's paper proposed the Turing test, which set the goal for decades. ELIZA (1966, Joseph Weizenbaum) imitated a therapist using pattern matching alone. Weizenbaum's secretary asked him to leave the room so she could talk to it privately, an early sign of the emotional attachment people now have to ChatGPT. PARRY (1972) simulated a paranoid patient well enough to fool psychiatrists, and it was later connected to ELIZA. ALICE (1995, 41,000 handwritten patterns) and SmarterChild (2001, AOL Instant Messenger) came next. All of them were rules or scripts that a human wrote in advance. CJ's ELIZA-style demo uses a few if statements, such as "I feel X" → "Why do you feel X?", plus random fallback replies, and still seems smart. The key idea is the **black box**: input → process → output. You can later swap the process for something smarter, like an LLM.

### 3. Neural networks and backpropagation

A model is a **neural network**: layers of connected neurons, where each connection has a learned **weight**.

-   **1943:** McCulloch and Pitts model neurons as on/off logic gates.
-   **1958:** Rosenblatt builds the Perceptron, a physical machine the press hyped as a "conscious computer".
-   **1969:** Minsky and Papert prove a single-layer perceptron can't solve XOR. Multi-layer networks can, but nobody knew how to train them.
-   **1986:** Rumelhart, Hinton and Williams publish **backpropagation**: predict, measure the error, send it backward through the layers, adjust the weights, and repeat.

In the demo, a single-layer network never solves XOR, while a multi-layer network gets there after about 800 iterations. The main point is that **a model is just a file of weights**: 3 numbers for the single-layer network, a few more for the multi-layer one. Every neural network, including GPT and Claude, works on the same principle at a much larger scale.

### 4. Tokenization (BPE)

Before text can go into a network it has to be split into **tokens**. Tokens are subword pieces, not whole words or single characters: "tokenization" might become "token" + "ization". The split comes from **Byte Pair Encoding**, a 1994 compression algorithm by Philip Gage. In 2015, Sennrich and colleagues adapted it for neural machine translation. BPE repeatedly merges the most frequent pair of symbols. Common words stay whole and rare words are split, and it works for any language, code or emoji without special rules. Token counts matter in practice because they set API cost and how much fits in the context window. In the demo, text is first split with a regex (merges never cross word boundaries), words are counted by frequency, and pairs are merged up to a maximum number of merges. On the Bee Movie script with fewer merges allowed, a rare word like "according" ends up as 4 tokens.

### 5. Embeddings

Token IDs are arbitrary numbers with no meaning. The theory behind giving them meaning goes back to Frege's context principle (1884) and Firth's line "You shall know a word by the company it keeps" (1957). In 2013, Mikolov's **Word2Vec** turned this into vectors: king − man + woman ≈ queen, a relationship nobody taught the model. A vector is a point in a space with many dimensions: 300 in Word2Vec, 12,288 in GPT-3. Similar meanings end up close together, measured with **cosine similarity**. The demo trains a skip-gram model on about 100 sentences. It builds word pairs inside a window of about 5 words (3,970 pairs), starts with random 32-dimensional vectors, pulls words that appear together closer, and pushes unrelated words apart. Analogies such as kitten − cat + dog = puppy emerge. Modern embedding models scale this up to whole sentences and contexts.

### 6. The transformer

By 2016, Google's translation models used LSTMs, which read one word at a time and were therefore slow. **Attention**, from Bahdanau, Cho and Bengio in 2014, let a model look back at the relevant input words, but it was added onto the LSTMs. In 2017, the paper "Attention Is All You Need" dropped the sequential part entirely. That 15-page, freely available PDF is the blueprint behind GPT, Claude and Gemini.

Each **block** has two parts:

-   **Self-attention:** every token produces a query, a key and a value. Matching queries against keys mixes in context, so "bank" means something different next to "river" than next to "money".
-   **Feed-forward:** a small two-layer network refines each token on its own.

**Multi-head attention** runs attention many times in parallel, and the heads specialize during training without being told what to focus on. Blocks are stacked dozens to hundreds deep. Roughly, early layers capture syntax, middle layers meaning, and late layers reasoning. Under the hood it is almost all matrix multiplication.

CJ's demo is a 52,000-parameter transformer trained on about 30 children's stories, with a 32-token context, 6 layers and positional embeddings. Training it took about 1.5 hours on a CPU.

### 7. Sampling and autoregressive generation

A transformer outputs **logits**, a raw score for every token in the vocabulary. **Softmax** turns those scores into probabilities that add up to 1. The model then **samples** a token rather than always taking the top one. **Temperature** controls randomness: 0 gives the same token every time, and around 1.5 gets chaotic. **Top-p** limits sampling to the tokens that make up the top share of the probability mass. The chosen token is appended to the input and the whole process runs again. This loop is **autoregressive generation**: the model has no plan and writes one blind step at a time. A production request bundles the system prompt, the full conversation history and the new message. The model keeps no memory between requests, so the history *is* its memory. Everything has to fit in the **context window**, which ranges from about 100K to millions of tokens. Long chats can degrade or produce hallucinations as attention gets spread over more text.

### 8. From autocomplete to assistant: training phases and tools

**Pre-training** on huge datasets (Common Crawl, Wikipedia, Reddit, GitHub, books, papers and copyrighted material) produces a "fancy autocomplete". **Fine-tuning** on curated question-and-answer pairs makes it respond like a chatbot. **RLHF** has hired humans rank responses, and what counts as "good" is up to the company and those raters. The result is still just a weights file that can only produce tokens. **Tools** extend it: tool descriptions go into the context, and the model is fine-tuned to output a structured call, such as JSON. A **harness**, for example a code editor or desktop app, runs the call (web search, code execution, file search) and adds the result to the conversation history. The model itself never reaches outside. Mixture of experts and thinking modes are mentioned but left for future videos.

### 9. Conclusion: from Dartmouth to "alien intelligence"

In 1956, McCarthy, Minsky, Rochester and Shannon held the Dartmouth workshop with a $7,500 grant. It was the first use of the term "artificial intelligence", and they expected one summer to be enough. Seventy years later, one architecture from one paper powers products used by billions of people. The transformer may not be the final architecture, though, and the next breakthrough could look completely different. All the research is public, open-weight models can be downloaded and run, and CJ's code is linked in the video description. CJ's view is that LLMs are the most sophisticated pattern-matching autocomplete ever built, without true understanding. They learn only from written text, which is one form of human communication and not how the brain works. CJ suggests "alien intelligence" describes them better than "artificial intelligence": intelligent, but not a copy of human intelligence.

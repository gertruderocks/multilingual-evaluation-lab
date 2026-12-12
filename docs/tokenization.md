# Tokenization

Tokenization converts text into a sequence of numbers a model can process. A tokenizer splits the text into pieces called **tokens** and looks up each piece’s numeric ID in its vocabulary. A token can represent a whole word, part of a word, or a character such as punctuation. [How tokenizers work](https://huggingface.co/docs/tokenizers/main/guides/pipeline)

In mini-experiment #4, both E5 and FinBERT used one token for Finnish *Ruoka* (“food”) and two for *Ruuassa* (“in the food”). Both split *Ruuassa* into *Ruu* and *assa*. The Finnish ending is *-ssa*, so the second token groups it with the preceding *a*. The example shows how a model receives the word and where the split falls relative to the grammatical ending. [Worked Finnish example](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/04-fiwiki-tokenization-dense/README.md#one-article-two-searches)

---

# Research questions

This repository investigates questions such as:

- How do different tokenizers segment morphologically rich languages?
- Which tokenization strategies work best across language families?
- How do writing systems influence tokenization?
- How does tokenization affect multilingual embeddings?
- How does tokenization influence retrieval performance?
- How well do multilingual tokenizers support underrepresented languages?
- How does historical language contact influence tokenizer vocabularies?

---

# What is tokenization?

A tokenizer has a fixed vocabulary for a given model. Many models use **subword tokenization**. Their vocabularies include pieces of words, so the tokenizer can build up a word it has never seen as a single entry. The numeric IDs identify those pieces. The model uses those IDs to compute representations such as embeddings. [Tokenization algorithms and examples](https://huggingface.co/docs/transformers/tokenizer_summary)

---

# Common tokenization algorithms

Representative approaches include:

- Byte Pair Encoding (BPE)
- SentencePiece
- WordPiece
- Unigram Language Model
- Byte-level BPE

Different tokenizers often produce substantially different segmentations for the same text.

---

# Why tokenization matters

Each token takes one position in the model’s input. When a word takes more tokens, less text may fit in a passage with a fixed token limit. Token counts describe how the text is represented. To measure search quality, evaluate the results the full system returns.

---

# Morphology and tokenization

Morphology describes how words are built and how their forms change. A tokenizer may split a word at a different place from its grammatical parts.

Potential comparisons include:

- Finnish
- Estonian
- Meänkieli
- North Sámi
- Turkish
- Azerbaijani
- Russian
- Dutch

Research questions include:

- Which languages produce the greatest token fragmentation?
- Which morphological structures are preserved?
- Which tokenizers best represent productive morphology?

---

# Writing systems

Writing systems also influence tokenizer behavior.

Potential investigations include:

- Latin alphabet
- Cyrillic
- historical orthographies
- diacritics
- Unicode normalization

Research questions include:

- How does script influence vocabulary efficiency?
- How are multilingual vocabularies shared across scripts?
- How do tokenizers handle orthographic variation?

---

# Comparative multilingual analysis

Rather than evaluating tokenizers using only aggregate statistics, this repository investigates why tokenization differs across languages.

Potential comparisons include:

- Finnish ↔ Estonian
- Finnish ↔ Russian
- Dutch ↔ German
- Russian ↔ Ukrainian
- Azerbaijani ↔ Turkish
- North Sámi ↔ Norwegian

These comparisons explore:

- language family relationships
- language contact
- morphology
- writing systems
- vocabulary overlap
- resource availability

---

# Tokenization metrics

Potential evaluation methods include:

- average tokens per word
- token fragmentation
- vocabulary coverage
- unknown token frequency
- sequence length
- compression ratio
- tokenizer efficiency

These metrics help explain downstream model behavior.

---

# Example datasets

Potential datasets include:

- FLORES-200
- MASSIVE
- Universal Dependencies
- OPUS
- OSCAR
- Wikipedia
- Common Crawl

Additional datasets may be incorporated as the repository evolves.

---

# Future experiments

Potential investigations include:

- Compare BPE and SentencePiece across language families.
- Measure token fragmentation for morphologically rich languages.
- Compare tokenizer efficiency across writing systems.
- Evaluate multilingual tokenizer vocabularies.
- Compare tokenization for related and unrelated languages.
- Analyze tokenizer behavior for underrepresented languages.
- Visualize token boundaries across languages.
- Build an interactive tokenizer comparison dashboard.

---

# Repository connections

General concepts:

- `embeddings.md`
- `retrieval.md`
- `retrieval-augmented-generation.md`
- `evaluation.md`

Comparative methodology:

- `comparative-methodology.md`
- `language-families.md`
- `language-contact.md`
- `underrepresented-languages.md`

Language-specific case studies:

See the individual language profiles in `docs/languages/` for language-specific tokenization considerations.
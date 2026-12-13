# Russian

## AI engineering profile

Russian is an East Slavic language written in Cyrillic. In technical help search, Russian terms can appear alongside Latin-script commands, product names, or codes. Study 11 uses that mix to test when repairing one mistyped word helps a reader and when it changes an intentional identifier. [Russian studies](../../README.md#russian-studies)

---

## Why Russian is an important benchmark

Russian provides an excellent benchmark because it combines:

- extensive digital language resources
- rich fusional morphology
- the Cyrillic writing system
- strong multilingual NLP support
- extensive multilingual corpora
- long histories of language contact with neighboring language families

This makes Russian valuable for investigating multilingual AI across both linguistic and regional dimensions.

---

## Language family

**Indo-European**

→ Slavic

→ East Slavic

Closely related languages include:

- Ukrainian
- Belarusian

Useful comparison languages include:

- Finnish
- Estonian
- Erzya
- Azerbaijani
- Georgian
- Latvian

---

## Writing system

Modern Russian uses the Cyrillic alphabet.

Topics of interest include:

- Cyrillic tokenization
- Unicode normalization
- multilingual vocabularies
- cross-script retrieval

Research questions:

- How do multilingual tokenizers represent Cyrillic?
- Does script influence multilingual retrieval?
- How efficiently do multilingual vocabularies represent Russian?

---

## Morphology

Russian exhibits rich fusional morphology.

Characteristics include:

- grammatical case
- grammatical gender
- verbal aspect
- extensive inflection
- derivational morphology

Research questions:

- How does fusional morphology influence tokenization?
- Which embedding models best represent Russian?
- How does Russian compare with Finnish and Turkish?

---

## Tokenization

Russian provides valuable opportunities for tokenizer evaluation.

Potential investigations:

- Byte Pair Encoding (BPE)
- SentencePiece
- WordPiece
- Byte-level tokenization

Research questions:

- How efficiently are Russian word forms represented?
- How does Cyrillic influence tokenizer vocabularies?
- How does Russian compare with Ukrainian and Finnish?

---

## Embeddings

Potential investigations include:

- multilingual embedding alignment
- nearest-neighbor inspection
- semantic similarity
- clustering analysis

Research questions:

- How closely are Russian embeddings aligned with Ukrainian?
- How well do multilingual embeddings represent fusional morphology?
- How does script influence multilingual embedding spaces?

---

## Retrieval

In study 11, I compared two triggers for keyboard-layout repair on 40 Russian Calc help pages. The missing-token trigger recovered two tasks whose result lists were already nonempty. It also rewrote a deliberate code and returned an unrelated article. [11 · Russian keyboard-layout errors in help search](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/11-ru-calc-keyboard-repair/README.md)

In study 12, offering a correction preserved the original results until acceptance. A guard for explicit code lookups kept both guide recoveries but still produced three false offers across six literal lookups. Tests check that dismissal keeps the typed query and ranking intact. [12 · Optional keyboard correction](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/12-ru-optional-keyboard-repair/README.md)

A separate cross-language study would ask whether Russian queries can retrieve relevant Estonian or Finnish documents. [Study plans](../../README.md#future-investigations)

Potential investigations include:

- semantic search
- multilingual retrieval
- Retrieval-Augmented Generation (RAG)
- cross-lingual retrieval

Research questions:

- How well do multilingual embedding models support Cyrillic retrieval?
- Which retrieval models perform best across writing systems?

---

## Translation

Interesting language pairs include:

- Russian ↔ Ukrainian
- Russian ↔ Finnish
- Russian ↔ Estonian
- Russian ↔ Azerbaijani
- Russian ↔ Georgian
- Russian ↔ English

Research questions:

- How does language family influence multilingual translation?
- How does language contact influence translation quality?
- How does script influence multilingual translation?

---

## Language contact

Russian has experienced centuries of interaction with neighboring language communities across Northern Eurasia.

Within this repository, Russian provides valuable opportunities to investigate multilingual AI in settings involving:

- Finnic languages
- Uralic languages
- Turkic languages
- Baltic languages
- Kartvelian languages

Research questions:

- How does long-term language contact influence multilingual embeddings?
- Can language contact improve multilingual retrieval?
- How should multilingual evaluation account for regional multilingualism?

---

## Language resources

Potential resources include:

- Universal Dependencies
- Hugging Face models
- Stanza
- OPUS
- Wikipedia
- Common Crawl
- Taiga Corpus

---

## Example datasets

Potential datasets include:

- FLORES-200
- MASSIVE
- MIRACL
- MTEB
- OPUS
- Universal Dependencies

---

## Interesting research papers

Future bibliography.

Potential topics include:

- Russian NLP
- multilingual embeddings
- Cyrillic tokenization
- multilingual retrieval
- cross-lingual transfer

---

## Future experiments

Potential investigations include:

- Compare Russian and Ukrainian tokenization.
- Compare Russian and Finnish multilingual retrieval.
- Compare Cyrillic and Latin tokenization.
- Evaluate multilingual embeddings across Slavic and Uralic languages.
- Measure multilingual reasoning using Russian prompts.
- Build visualizations of multilingual embedding neighborhoods.
- Investigate language contact across Northern Eurasia.

---

## Why this language belongs in the Multilingual Evaluation Lab

Russian offers a comparison for investigating fusional morphology, Cyrillic tokenization, and multilingual AI across Northern Eurasia.

Its combination of rich linguistic resources, extensive multilingual datasets, and long history of interaction with Uralic, Turkic, Baltic, and Caucasian language communities makes it uniquely valuable for studying how language family relationships, writing systems, and language contact influence modern multilingual AI systems.

---

## Repository connections

Related language profiles:

- Ukrainian
- Finnish
- Estonian
- Erzya
- Azerbaijani
- Georgian
- Latvian

Related documentation:

- `language-families.md`
- `language-contact.md`
- `comparative-methodology.md`
- `tokenization.md`
- `morphology.md`
- `embeddings.md`
- `retrieval.md`
- `evaluation.md`
- `multilingual-llms.md`

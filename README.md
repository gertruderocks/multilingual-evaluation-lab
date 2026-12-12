# Multilingual Evaluation Lab

I run small, reproducible experiments on multilingual search and language models. I’m focusing on studies I can carry out independently, with more work in Finnish followed by Estonian and other languages.

The first studies started with a Finnish search problem. A search for *ruuassa* (“in the food”) can miss an article that uses *ruoka* (“food”).

[Published mini-experiments](#published-mini-experiments) · [Future experiments](#future-investigations) · [Evaluation methods](#evaluation-approach)

## Current focus

### Published mini-experiments

The three studies start with Finnish Wikipedia searches that miss the intended article. They trace the problem back to which dictionary forms the search uses and what it keeps from a word analyzer.

| Experiment | What I found |
| --- | --- |
| [01 · Exact-word and dictionary-form search](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/01-fiwiki-retrieval/README.md) | For 20 searches where the exact search word was absent from the intended article, dictionary-form matching brought 12 of the intended articles into the first ten results. |
| [02 · Expanding ambiguous searches](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/02-fiwiki-query-expansion/README.md) | Keeping the typed word and trying possible dictionary forms put the intended article among the first ten results in each of the eight searches that had missed it. The first-pass review also found off-topic additions. |
| [03 · Comparing two word analyzers](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/03-finnish-analyzers/README.md) | For 13 of 60 test words, the search rule kept the expected dictionary form only from PyOmorfi. PyVoikko had returned the same form alongside a breakdown of the compound, and the code skipped that reading. |

I publish the test inputs, scoring code, saved results, and replay instructions so readers can rerun the comparisons and trace individual failures. [Mini-experiments repository](https://github.com/gertruderocks/multilingual-nlp-mini-experiments)

### Future investigations

Possible Finnish follow-ups include testing whether better handling of compounds improves search, examining how tokenizers split words, and comparing keyword and embedding-based search. For Estonian, I’ll build the test cases from Estonian sources. Later experiments may explore cross-lingual retrieval, how well sources support AI answers, prompt regression testing, and evaluation for languages with fewer digital resources. [Series roadmap](https://github.com/gertruderocks/multilingual-nlp-mini-experiments#next-studies)

## Evaluation approach

**Scope → evidence → allowed claim**

I define the task and scoring rules before running an evaluation. I version the test set, configuration, and judgments so the result can be traced back to the evidence. When reporting results, I include sample sizes, exclusions, and individual errors that help explain the scores. [Evaluation lifecycle](docs/evaluation-lifecycle.md) · [Comparative methodology](docs/comparative-methodology.md)

## Earlier designs

- The July [evaluation strategy](docs/adr/003-evaluation-strategy.md) records an English–Finnish groundedness proposal about whether retrieved passages support the claims in an AI answer.
- The August [Finnish retrieval plan](https://github.com/gertruderocks/multilingual-evaluation-lab/blob/27e54186ec8f80d37d167ea9fb0bbd0eff6b2ba6/README.md) explored human relevance judgments. Related design notes considered how to compare ratings after a rubric change.
- The [original mini-experiment #1 proposal](https://github.com/gertruderocks/multilingual-evaluation-lab/blob/8d68abe5cd47763de5ddfc4d1de9e9de333f20ff/README.md#mini-experiment-1-finnish-wikipedia-self-retrieval) documents the planned retrieval comparison before the published runs.

## Language coverage

Finnish is the current study language. The [language notes](docs/languages/) cover Finnish, Estonian, North Sámi, Swedish, Norwegian, Dutch, and Russian. Future language comparisons depend on a specific question and suitable data.

## Documentation

- [Evaluation](docs/evaluation.md) covers metrics, human judgments, and evaluation design.
- [Retrieval](docs/retrieval.md), [morphology](docs/morphology.md), and [tokenization](docs/tokenization.md) cover how search systems match words and rank results.
- [Language families](docs/language-families.md) and [language contact](docs/language-contact.md) cover possible comparisons across languages.

## Longer-term study

### Finnish V1

I’d like to return to this study plan for evaluating Finnish word forms in context with native-speaker review.

<details>
<summary>Finnish V1 study design</summary>

**Planned human evaluation.** Can a language model produce the right form of a Finnish word in context? The study focuses on suffixes and vowel harmony, which affects the vowels in some Finnish endings. The design calls for about 40 scored items and three native Finnish reviewers.

Before collecting ratings, I’ll version the test items, model outputs, rubric, and analysis plan. Reviewers would practice using the rubric, judge outputs independently, and resolve disagreements by type. I plan to preserve the original ratings and record resolved decisions separately. The report will describe which items reviewers covered, how often they agreed, and where uncertainty or flaws in the test items affect the findings.

</details>

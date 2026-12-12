# Multilingual Evaluation Lab

I design small, reproducible evaluations of multilingual search and language models. I focus on studies I can carry out independently and publish with enough detail for someone else to rerun. I’ve published four studies on Finnish search. Estonian is next, and I have open questions I’d like to revisit in Finnish.

[Published mini-experiments](#published-mini-experiments) · [Future experiments](#future-investigations) · [Evaluation methods](#evaluation-approach)

## Current focus

### Published mini-experiments

A search for *ruuassa* (“in the food”) can miss an article that uses *ruoka* (“food”). I used problems like this to investigate what search matches, how it handles ambiguous words, and what changes when it ranks results by similarity between texts.

- **#1 · Word matching.** I tested whether converting words to dictionary forms such as *ruoka* helped search find the target article. [Mini-experiment #1](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/01-fiwiki-retrieval/README.md)
- **#2 · Ambiguous searches.** I kept the original search word and tried its possible dictionary forms, then checked which target pages came back and reviewed the added results for relevance. [Mini-experiment #2](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/02-fiwiki-query-expansion/README.md)
- **#3 · Word analyzers.** I compared two tools that suggest dictionary forms and traced which suggestions my search code kept. [Mini-experiment #3](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/03-finnish-analyzers/README.md)
- **#4 · How models split text and rank articles.** I looked at tokenization, the step that converts text into numbered units a model can process. I also compared keyword search with E5, a model that represents text so the search can rank matches by similarity. [Mini-experiment #4](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/04-fiwiki-tokenization-dense/README.md)

The series overview brings together the results from all four studies. Each write-up includes an example and links to the test inputs, code, saved results, and replay instructions. [Finnish results and study overview](https://github.com/gertruderocks/multilingual-nlp-mini-experiments#finnish-studies)

### Future investigations

**Estonian is next.** I’ll build a new set of searches from Estonian sources and reuse the ranking measures from the Finnish comparison. [Estonian study plan](https://github.com/gertruderocks/multilingual-nlp-mini-experiments#estonian-study)

**More Finnish studies.** I’d like to test whether keeping whole compounds improves search, reduce the off-topic results from adding dictionary forms, and compare keyword and similarity search on Finnish help questions. [Finnish follow-up ideas](https://github.com/gertruderocks/multilingual-nlp-mini-experiments#finnish-follow-up-ideas)

Later, I may test search across languages, check whether retrieved sources support an AI answer, or measure how changes to a prompt affect model performance. I’m also interested in evaluating languages with fewer digital resources.

## Evaluation approach

**Scope → evidence → allowed claim**

I define the task and scoring rules before running an evaluation. I version the test set, configuration, and judgments so the result can be traced back to the evidence. When reporting results, I include sample sizes, exclusions, and individual errors that help explain the scores. [Evaluation lifecycle](docs/evaluation-lifecycle.md) · [Comparative methodology](docs/comparative-methodology.md)

## Earlier designs

- The July [evaluation strategy](docs/adr/003-evaluation-strategy.md) records an English–Finnish groundedness proposal about whether retrieved passages support the claims in an AI answer.
- The August [Finnish retrieval plan](https://github.com/gertruderocks/multilingual-evaluation-lab/blob/27e54186ec8f80d37d167ea9fb0bbd0eff6b2ba6/README.md) explored human relevance judgments. Related design notes considered how to compare ratings after a rubric change.
- The [original mini-experiment #1 proposal](https://github.com/gertruderocks/multilingual-evaluation-lab/blob/8d68abe5cd47763de5ddfc4d1de9e9de333f20ff/README.md#mini-experiment-1-finnish-wikipedia-self-retrieval) documents the planned retrieval comparison before the published runs.

## Language coverage

The published studies use Finnish. The [language notes](docs/languages/) include Estonian, North Sámi, Swedish, Norwegian, Dutch, and Russian as well as Finnish. I choose further comparisons based on the question and the available data.

## Documentation

- [Evaluation](docs/evaluation.md) covers metrics, human judgments, and evaluation design.
- The search and language notes cover how search ranks matches, how words change form, and how models turn text into tokens. [Retrieval](docs/retrieval.md) · [Morphology](docs/morphology.md) · [Tokenization](docs/tokenization.md)
- [Language families](docs/language-families.md) and [language contact](docs/language-contact.md) cover possible comparisons across languages.

## Longer-term study

### Finnish V1

I’d like to return to this study plan for evaluating Finnish word forms in context with native-speaker review.

<details>
<summary>Finnish V1 study design</summary>

**Planned human evaluation.** Can a language model produce the right form of a Finnish word in context? The study focuses on suffixes and vowel harmony, which affects the vowels in some Finnish endings. The design calls for about 40 scored items and three native Finnish reviewers.

Before collecting ratings, I’ll version the test items, model outputs, rubric, and analysis plan. Reviewers would practice using the rubric, judge outputs independently, and resolve disagreements by type. I plan to preserve the original ratings and record resolved decisions separately. The report will describe which items reviewers covered, how often they agreed, and where uncertainty or flaws in the test items affect the findings.

</details>

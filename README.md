# Multilingual Evaluation Lab

I design reproducible evaluations for multilingual search and AI. This repository holds the methods, rubrics, and study plans behind that work. The published studies cover Finnish and Estonian search and include a Finnish–Estonian tokenizer comparison. I use fixed test cases and saved results so a teammate can rerun a check and trace a result to the stage that produced it.

[Published mini-experiments](#published-mini-experiments) · [Future experiments](#future-investigations) · [Evaluation methods](#evaluation-approach)

## Current focus

### Published mini-experiments

- **Finnish.** Four studies cover dictionary-form matching, query expansion, analyzer output, and similarity search. In #3, I traced missing compound forms to the filter that processed an analyzer’s output. [Finnish studies #1–#4](https://github.com/gertruderocks/multilingual-nlp-mini-experiments#finnish-studies) · [Analyzer audit](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/03-finnish-analyzers/README.md)
- **Estonian.** Three studies test dictionary-form search, query expansion, and short and long forms of the same word. In #6, I tracked which targets expansion recovered and which added results were off-topic. Both measures matter when deciding whether to expand an ambiguous query. [Estonian studies #5–#7](https://github.com/gertruderocks/multilingual-nlp-mini-experiments#estonian-studies) · [Query expansion study](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/06-etwiki-query-expansion/README.md)
- **Finnish and Estonian.** In #8, two tokenizers returned the same number of pieces for two Estonian words but split them at different positions. The write-up shows what to record alongside token counts when reviewing a tokenizer change. [Tokenizer comparison #8](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/08-fi-et-tokenization/README.md)

Each write-up includes a worked example, test inputs, code, saved results, and replay instructions. [All eight studies](https://github.com/gertruderocks/multilingual-nlp-mini-experiments)

### Future investigations

**More Estonian search.** For #9, I plan to compare Estonian queries that use different wording to find the same page, including variants influenced by English or Russian. [Estonian follow-up](https://github.com/gertruderocks/multilingual-nlp-mini-experiments#estonian-follow-up)

**Russian-language search.** I’d like to return to a July study idea and test whether Russian queries can retrieve relevant Estonian or Finnish documents. [Russian retrieval notes](docs/languages/russian.md#retrieval)

**More Finnish studies.** I’d like to test whether keeping whole compounds improves search, reduce the off-topic results from adding dictionary forms, and compare keyword and similarity search on Finnish help questions. [Finnish follow-up ideas](https://github.com/gertruderocks/multilingual-nlp-mini-experiments#finnish-follow-up-ideas)

I’m also interested in checking whether retrieved sources support an AI answer, measuring how changes to a prompt affect model performance, and evaluating languages with fewer digital resources.

## Evaluation approach

**Scope → evidence → allowed claim**

I define the task and scoring rules before running an evaluation. I version the test set, configuration, and judgments so the result can be traced back to the evidence. When reporting results, I include sample sizes, exclusions, and individual errors that help explain the scores. [Evaluation lifecycle](docs/evaluation-lifecycle.md) · [Comparative methodology](docs/comparative-methodology.md)

## Earlier designs

- The July [evaluation strategy](docs/adr/003-evaluation-strategy.md) records an English–Finnish groundedness proposal about whether retrieved passages support the claims in an AI answer.
- The August [Finnish retrieval plan](https://github.com/gertruderocks/multilingual-evaluation-lab/blob/27e54186ec8f80d37d167ea9fb0bbd0eff6b2ba6/README.md) explored human relevance judgments. Related design notes considered how to compare ratings after a rubric change.
- The [original mini-experiment #1 proposal](https://github.com/gertruderocks/multilingual-evaluation-lab/blob/8d68abe5cd47763de5ddfc4d1de9e9de333f20ff/README.md#mini-experiment-1-finnish-wikipedia-self-retrieval) documents the planned retrieval comparison before the published runs.

## Language coverage

The language notes cover the published work in Finnish and Estonian and describe possible studies in Russian, North Sámi, Swedish, Norwegian, and Dutch. I choose comparisons based on the evaluation question and available data. [Language notes](docs/languages/)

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

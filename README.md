# Multilingual Evaluation Lab

I design reproducible evaluations for multilingual search and AI in Finnish, Estonian, Russian, and Dutch. I test whether search finds usable guidance as wording or keyboard layout changes and whether a support decision follows the policy that applies. This repository holds the methods, rubrics, and study plans. The mini-experiments include fixed cases and saved results so a teammate can replay the checks.

[Published mini-experiments](#published-mini-experiments) · [Dutch and Finnish travel support](#dutch-and-finnish-travel-support) · [Dutch hotel search](#dutch-hotel-search) · [Russian studies](#russian-studies) · [Future experiments](#future-investigations) · [Evaluation methods](#evaluation-approach)

## Current focus

### Published mini-experiments

Each write-up includes a worked example, test inputs, code, saved results, and replay instructions. In the lexical search studies, a **lemma** is a word’s dictionary headword. **Lemmatization** is the step that maps a written form to that headword.

#### Finnish studies

- Lemmatized BM25 put the intended article in the top ten for 12 of 20 inflected queries. Surface-form BM25, which matches normalized tokens as written, missed all 20. [01 · Surface-form and lemmatized search](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/01-fiwiki-retrieval/README.md)
- Expanding the query with candidate lemmas moved all eight previously missed targets into the top ten. A first-pass review labeled 23 of the 46 added results off-topic. [02 · Query expansion for ambiguous words](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/02-fiwiki-query-expansion/README.md)
- I traced missing compound lemmas to a filter that skipped analyses listing both the whole-word lemma and its components. [03 · Comparing two Finnish morphological analyzers](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/03-finnish-analyzers/README.md)
- Dense retrieval with E5-small put the intended article in the top ten for 19 of 20 inflected queries. The original lemmatized BM25 baseline did so for 12 of 20. [04 · Finnish tokenization and retrieval](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/04-fiwiki-tokenization-dense/README.md)
- On Finnish Calc help, a dense search setup using E5-small put actionable instructions first on 10 of 17 tasks with a confirmed answer. Expanded BM25 did so on 7. The follow-up also measures what each ranking method costs and checks what readers see when the collection lacks an answer. [04.1 · Finnish help search](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/04-fiwiki-tokenization-dense/fi-help-search/README.md)

#### Estonian studies

- Lemmatized BM25 put 11 of 12 intended articles in the top ten. Vabamorf proposed two distinct lemmas for the remaining query, so the search rule kept the surface form and missed its target. [05 · Surface-form and lemmatized search](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/05-etwiki-retrieval/README.md)
- Expanding the query that 05 missed with both candidate lemmas brought its intended article to first place. A first-pass review also found 10 off-topic results added across three new queries. [06 · Query expansion for ambiguous words](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/06-etwiki-query-expansion/README.md)
- Adding a context word from the *Aasta* article moved it from tied 22nd–23rd to second, with an off-topic article still first. Requiring both query word groups also excluded the intended slush and snow articles on two other queries. [06.1 · When context words help Estonian query expansion](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/06-etwiki-query-expansion/context-queries/README.md)
- The short and long illative forms in all five pairs mapped to the same lemma and produced the same rank for the intended article. The regression check tracks the term each query sends to the ranker and the intended article’s rank. [07 · Regression checks for paired Estonian query forms](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/07-etwiki-illatives/README.md)
- Three of ten new alternative wordings returned zero results. In the pilot, the Booking.com page stayed first for all three wordings, even when the changed booking verb was absent from the index. [09 · Wording changes in Estonian search](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/09-etwiki-wording/README.md)
- An alias improved the rank of two guides in a mock training portal. It also added an irrelevant registration guide to a spelling lookup whose glossary stayed first. That failed a release criterion I set before scoring. [10 · Release review of an Estonian search alias](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/10-estonian-search-alias/README.md)

#### Finnish and Estonian comparison

- Two Estonian forms had equal token counts and different suffix alignment across the two tokenizers. The check also flags overlapping character offsets that prevent a reliable alignment classification. [08 · What token counts miss in Finnish and Estonian](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/08-fi-et-tokenization/README.md)

#### Russian studies

- Checking for a missing token recovered two tasks whose original Russian Calc help searches already returned pages. The same keyboard-layout rule rewrote an intentional identifier and failed the preset criteria for a broader trial. [11 · Russian keyboard-layout errors in help search](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/11-ru-calc-keyboard-repair/README.md) · [Russian retrieval notes](docs/languages/russian.md#retrieval)
- An optional correction preserved the typed query and results until acceptance. A guard kept both guide recoveries and cut false offers from five to three across six literal lookups, still above the release threshold. [12 · Optional keyboard correction for Russian help search](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/12-ru-optional-keyboard-repair/README.md)

#### Dutch and Finnish travel support

- On fictional car rentals, Dutch and Finnish could agree on the wrong branch’s policy. Filtering by booking details raised correctness in both languages from two to eight of eight complete reservations at the frozen ranking settings. The follow-up audit checks where that gain depends on trusted booking details. [13 · Same reservation, same answer](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/13-nl-fi-rental-policy/README.md)
- When a reservation had separate rental and deposit rules, the evidence check stopped eight answers based on contradictory or incomplete localized text. Two wrong-charge answers still passed, so the policy failed its release criteria. [13.1 · Rental payment or deposit](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/13-nl-fi-rental-policy/clause-check/README.md)

#### Dutch hotel search

- Filtering only the first two candidates hid all verified matches on three of 20 supported requests. Filtering the first three restored an eligible first result on all 20 and retained 24 of 40 eligible results. [14 · Dutch hotel search with required and excluded amenities](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/14-nl-amenity-search/README.md)

See how the studies build on one another in the [series overview](https://github.com/gertruderocks/multilingual-nlp-mini-experiments).

### Future investigations

**More Estonian search.** I’d like to test whether a narrower alias helps readers find training guides and preserves results for exact spelling and title lookups. [Estonian follow-up](https://github.com/gertruderocks/multilingual-nlp-mini-experiments#estonian-follow-up)

**More Russian search.** A cross-language study would ask whether Russian queries retrieve relevant Estonian or Finnish documents. [Russian retrieval notes](docs/languages/russian.md#retrieval)

**More Finnish studies.** I’d like to test whether keeping whole compounds improves search, reduce off-topic results from adding candidate lemmas, and have Finnish-speaking reviewers judge fresh help queries before choosing a default search method. [Finnish follow-up ideas](https://github.com/gertruderocks/multilingual-nlp-mini-experiments#finnish-follow-up-ideas) · [Help search pilot criteria](https://github.com/gertruderocks/multilingual-nlp-mini-experiments/blob/main/experiments/04-fiwiki-tokenization-dense/fi-help-search/README.md#what-i-would-take-into-a-pilot)

I’m also interested in checking whether retrieved sources support an AI answer, measuring how changes to a prompt affect model performance, and evaluating languages with fewer digital resources.

## Evaluation approach

**Scope → evidence → allowed claim**

I define the task and scoring rules before running an evaluation. I version the test set, configuration, and judgments so the result can be traced back to the evidence. When reporting results, I include sample sizes, exclusions, and individual errors that help explain the scores. [Evaluation lifecycle](docs/evaluation-lifecycle.md) · [Comparative methodology](docs/comparative-methodology.md)

## Earlier designs

- The July [evaluation strategy](docs/adr/003-evaluation-strategy.md) records an English–Finnish groundedness proposal about whether retrieved passages support the claims in an AI answer.
- The August [Finnish retrieval plan](https://github.com/gertruderocks/multilingual-evaluation-lab/blob/27e54186ec8f80d37d167ea9fb0bbd0eff6b2ba6/README.md) explored human relevance judgments. Related design notes considered how to compare ratings after a rubric change.
- The [original mini-experiment 01 proposal](https://github.com/gertruderocks/multilingual-evaluation-lab/blob/8d68abe5cd47763de5ddfc4d1de9e9de333f20ff/README.md#mini-experiment-1-finnish-wikipedia-self-retrieval) documents the planned retrieval comparison before the published runs.

## Language coverage

The language notes cover Finnish and Estonian search and tokenization, Russian help search, Dutch hotel search, and Dutch–Finnish policy retrieval. They also document possible studies in North Sámi, Swedish, and Norwegian. [Language notes](docs/languages/)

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

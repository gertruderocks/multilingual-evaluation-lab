# Multilingual Evaluation Lab

Research notes and evaluation designs for multilingual NLP. The lab studies how AI systems represent language, retrieve information, and produce outputs that can be evaluated against explicit criteria.

## Current focus

Career Lab develops two complementary tracks. **Finnish V1** is the flagship human-reviewed study. **Mini Experiment #1** is the first in a series of small, mechanically scored NLP experiments. This repository documents the research plans and evaluation methods. Study results will be linked after a documented run.

### Finnish V1

Finnish V1 is a planned human evaluation of model-produced Finnish forms in sentence context, with a narrow focus on vowel harmony and suffix realization. The design targets about 40 scored items and three native Finnish reviewers.

The review plan calls for calibration, independent judgments, and adjudication by disagreement type. Preserve the original ratings and record adjudication separately. Report reviewer coverage, agreement, uncertainty, and item defects alongside the observed error patterns. The evidence supports conclusions about the tested items and outputs under the documented conditions.

Before collecting judgments, version the item set, model outputs, rubric, reviewer assignments, and analysis plan. Allow time for calibration and review on the flagship's own schedule.

### Mini Experiment #1: Finnish Wikipedia self-retrieval

**Research question.** How does Finnish inflection affect the rank of the correct Wikipedia article when exact word overlap drops?

Use a Finnish Wikipedia title as the query and its corresponding article as the known relevant document. The baseline uses title words that recur verbatim in the article body. The other conditions use a valid Finnish inflection of the same lemma and a non-morphological character edit matched for edit distance. The matched edit helps assess how much of a ranking change can be explained by sensitivity to surface form. Relevance comes from the title–article pairing, so the experiment can be scored without recruiting reviewers.

The design proposes raw-token BM25, lemmatized BM25, and a multilingual embedding retriever. Before the scored run, record the article snapshot, sampling and indexing rules, analyzer and retriever versions, control-matching rules, exclusions, and rank metrics such as Recall@10 and mean reciprocal rank. Report paired rank changes, usable sample sizes, and representative errors. Check for effects from title leakage, lexical overlap, and tokenization when interpreting the results.

The mini-experiments are planned as a separate project with shared evaluation code and a versioned specification for each study. The portfolio case study will link to the run artifacts, code, and data where available.

### Earlier designs

The July [evaluation strategy decision](docs/adr/003-evaluation-strategy.md) proposed an English–Finnish groundedness benchmark for a strict retrieval-augmented generation (RAG) workflow. It records the lab's approach to separating human and automated judgments and tracing answer claims to evidence.

The August [Finnish retrieval plan](https://github.com/gertruderocks/multilingual-evaluation-lab/blob/27e54186ec8f80d37d167ea9fb0bbd0eff6b2ba6/README.md) explored a human-reviewed relevance evaluation. Related bridge-study notes considered how to assess whether ratings remain comparable after a rubric change. The evaluation lifecycle carries forward the shared methods for versioning evidence and limiting claims.

## Evaluation approach

**Scope → evidence → allowed claim**

Start with a specific question. Document the task, language, dataset, configuration, scoring rules, and the evidence each evaluator can provide. Keep evaluation definitions, independent judgments, and measured results separately versioned. Report denominators, exclusions, error cases, limitations, and the conclusion the evidence supports.

An evaluation record should capture the input data and configuration, references or relevance judgments, evaluator outputs, and results. Use machine-readable records where they make a study easier to rerun or review. See the [evaluation lifecycle](docs/evaluation-lifecycle.md) and [comparative methodology](docs/comparative-methodology.md).

## Language coverage

Finnish is the current study language. The [language notes](docs/languages/) cover Finnish, Estonian, North Sámi, Swedish, Norwegian, Dutch, and Russian. Future comparisons depend on a defined evaluation question and suitable data.

## Documentation

- [Evaluation](docs/evaluation.md) covers metrics, human judgments, and evaluation design.
- [Retrieval](docs/retrieval.md) covers lexical and dense search and ranking metrics.
- [Morphology](docs/morphology.md) and [tokenization](docs/tokenization.md) describe linguistic and representation choices that can affect retrieval.
- [Language families](docs/language-families.md) and [language contact](docs/language-contact.md) provide a broader research inventory.

Planned documentation includes evaluator types, evaluation artifact schemas, and study reports with their supporting evidence.

## Future investigations

Possible mini-experiments include Finnish analyzer coverage and disagreement, tokenizer behavior across Finnish inflections, and an Estonian follow-up. Cross-lingual retrieval, multilingual embeddings, grounded answer evaluation, prompt regression testing, and evaluation in lower-resource language settings are longer-term research directions.

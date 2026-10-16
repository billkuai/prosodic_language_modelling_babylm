# Prosodic Language Modelling at BabyLM Scale: Evaluation Sets

This repository releases the evaluation data from the BabyLM Workshop 2026 archival paper:

> Bill K. S. Ku and Janet B. Pierrehumbert. 2026. **Prosodic Structure as a Critical Component in Phonemic Language Modelling at BabyLM Scale.** In *Proceedings of the BabyLM Workshop at EMNLP 2026*.

The paper trains BERT masked language models from scratch on the BabyLM 2025 corpus under four input representations (orthographic text plus three phonemic conditions of increasing prosodic richness), at the 10M and 100M word scales. The models are evaluated on three purpose-built tasks, each defined in the same representational space as training and restricted to infant-relevant vocabulary. This repository contains the data for all three:

1. **Lexical decision**: 4,129 real word / pseudoword pairs, controlled for triphone phonotactics in IPA space, including an adversarial *Inverted* category in which the pseudoword is phonotactically better formed than the real word.
2. **Concept boundary discrimination (CBD)**: 300 forced-choice probes contrasting a same-category word with a thematic foil and an unrelated foil.
3. **Semantic category induction (SCI)**: 68 early-vocabulary nouns in six categories, to be clustered without supervision.

CBD and SCI share one set of stimuli: 2,020 child-directed CHILDES excerpts, each rendered in the surface form of every condition.

## Repository layout

```
lexical_decision_dataset/
    eval_ortho.csv                 Ortho, 10M (spelling plus IPA columns)
    eval_p_goriely.csv             P-Goriely, 10M (IPA)
    eval_p_breaks.csv              P-Breaks, 10M (IPA)
    eval_prosody_NN.csv            Prosody-NN, 10M (IPA)
    eval_ortho_100M.csv            Ortho, 100M (spelling)
    eval_p_goriely_100M.csv        P-Goriely, 100M (IPA)
    eval_p_breaks_100M.csv         P-Breaks, 100M (IPA)
    eval_prosody_NN_100M.csv       Prosody-NN, 100M (IPA)
    contamination_stats.json       Filter A / Filter B rejection counts
    real_words_ipa.json            IPA forms of the full real-word candidate pool
    pseudowords_ipa.json           IPA forms of the screened pseudoword candidate pool
    *.png                          phonotactic score distributions of the two pools

semantic_benchmark_dataset/
    vocabulary.json                68 target words with category and corpus frequency
    excerpts.json                  2,020 CHILDES excerpts, rendered in every condition
    probes_v2.json                 300 CBD probes, each referencing four excerpts
    build_manifest_v2.json         build parameters, seed and source file hashes

LICENSE                            CC BY-NC-SA 3.0
```

Each folder has its own README with a full field reference.

## Conditions

The CSVs in `lexical_decision_dataset/` and the `text_*` fields in `excerpts.json` correspond to the paper's conditions as follows.

| Paper name | Input representation | Lexical decision files (10M, 100M) | Excerpt field |
|---|---|---|---|
| Ortho | Lowercased orthographic text (baseline) | `eval_ortho.csv`, `eval_ortho_100M.csv` | `text_ortho` |
| P-Goriely | Continuous IPA stream with no word boundaries or punctuation; `[UTT_BOUNDARY]` at utterance ends | `eval_p_goriely.csv`, `eval_p_goriely_100M.csv` | `text_phonemic_stripped` |
| P-Breaks | IPA plus ToBI break indices `[B2]` (intermediate phrase) and `[B4]` (intonation phrase), derived from a dependency parse | `eval_p_breaks.csv`, `eval_p_breaks_100M.csv` | `text_phonemic_break` |
| Prosody-NN | IPA plus `[B2]`/`[B4]` breaks and sentence-final boundary tones `[H%]`/`[L%]`, predicted by a neural annotator trained on the Boston University Radio News Corpus | `eval_prosody_NN.csv`, `eval_prosody_NN_100M.csv` | `text_phonemic_prosody_bert` |

All phonemic material was transcribed with eSpeak-NG (`en-us`) through the `phonemizer` library. The paper abbreviates the utterance boundary token as `[UTT]`; the literal string in the data is `[UTT_BOUNDARY]`.

`excerpts.json` also carries `text_phonemic_punc`, `text_phonemic_granular` and `text_phonemic_prosody_heuristic`. These are renderings for three further conditions that were explored during the project but not evaluated in the paper. They are kept so the stimuli can be reused for those representations.

## Lexical decision set

A model is shown a real word and a pseudoword and is scored correct if it assigns the real word the higher pseudo-log-likelihood (PLL). Accuracy is reported per category; chance is 0.50.

**Construction.** For practical reasons, pseudoword candidates are proposed by a trigram Markov chain over orthographic characters. Each candidate is then phonemised with the same eSpeak-NG pipeline that produced the training corpora, and everything that decides what enters the test set happens in IPA space. Phonotactic scores are log-probabilities under a type-based, Witten-Bell smoothed triphone model estimated from a training vocabulary. Pairing is carried out once, in the IPA space of P-Goriely, so that every condition at both scales is tested on identical items. Every pair is exactly matched in IPA phone count. Two filters guarantee item validity:

* **Filter A** admits a real word only if it is attested in `wordfreq` and, after WordNet lemmatisation, in the NLTK `words` list. This removed 38,601 of 82,548 corpus types (47%) as non-words such as web artefacts.
* **Filter B** rejects a pseudoword if its spelling occurs in the training vocabulary, or if its IPA form (verbatim, or with stress and length marks removed) matches the IPA form of any corpus word. Without this screen a large share of "pseudowords" are real words in IPA space: in the Inverted category alone, 3,244 candidates were rejected as homophones, more than the 2,000 pairs finally kept.

**Categories.**

| Category | Pairs | Definition |
|---|---|---|
| LexicalMemory | varies by condition | The real word is a single token in the condition's BPE vocabulary. Standard pair, scores matched within 2.0 log-probability units. |
| Composition | varies by condition | The real word spans several BPE tokens. Standard pair, scores matched within 2.0 log-probability units. |
| Inverted | 2,000 | Adversarial: the real word comes from the bottom of the phonotactic score distribution and the pseudoword from the top, so the pseudoword is always the better-formed item. A model relying on phonotactics alone will score at or below chance. |

There is one file per condition and scale. All eight files contain the same 4,129 pairs in the same row order, so every model is tested on identical word content. What differs between files is condition and scale specific:

* the LexicalMemory/Composition split, computed with that model's BPE tokeniser (vocabulary size 4,000 at 10M, 8,000 at 100M);
* the token count columns, under the same tokeniser;
* the score columns: the Ortho files hold the P-Goriely scores used for pairing, and the phonemic files hold the same IPA forms scored under that condition's own triphone model.

`eval_ortho_100M.csv` has no IPA columns; its rows align with `eval_ortho.csv`, which does. The category split per file:

| Condition | 10M LexicalMemory / Composition | 100M LexicalMemory / Composition |
|---|---|---|
| Ortho | 967 / 1,162 | 1,067 / 1,062 |
| P-Goriely | 485 / 1,644 | 908 / 1,221 |
| P-Breaks | 656 / 1,473 | 967 / 1,162 |
| Prosody-NN | 642 / 1,487 | 966 / 1,163 |

## Semantic benchmark

**Vocabulary.** 68 nouns from the MacArthur-Bates Communicative Development Inventories, all frequent in the BabyLM corpus: animals (12), food (12), body parts (12), household objects (12), clothing (11) and vehicles (9).

**Excerpts.** Thirty excerpts per word, except *stroller*, which has 10, drawn from the CHILDES portion of the BabyLM development split, so no excerpt appears in any model's training data. Each excerpt is a window of four to seven consecutive speaker turns from a single transcript session: an anchor turn containing the target word, plus up to three turns either side. Excerpts were rejected if they mentioned a target word from another category or a category label such as *animal* or *food*.

**CBD probes.** For the 30 targets that have a thematic foil inside the vocabulary, ten probes each. A probe references four excerpts: one anchored on the target, one on a different word of the same category, one on the thematic foil (a different-category word linked by a script, source, containment, location or function relation, e.g. *cat* and *milk*), and one on a word from an unrelated category. The primary metric is taxonomic versus thematic accuracy: the proportion of probes on which the target is closer to the same-category item than to the thematic foil (chance 0.50).

**SCI.** Word vectors aggregated over each word's excerpts are clustered into six groups with K-means and Ward agglomerative clustering, and scored against the category labels with the Adjusted Rand Index and Normalised Mutual Information.

In the paper all semantic representations are *target-anchored*: the mean of the final-layer hidden states at the subword positions of the target word, which isolates the word from the topic of the surrounding excerpt.

## Quick start

```python
import json
import pandas as pd

# Lexical decision: one condition
pairs = pd.read_csv("lexical_decision_dataset/eval_prosody_NN.csv")
print(pairs["category"].value_counts())

# Semantic benchmark
def load(name):
    with open(f"semantic_benchmark_dataset/{name}.json", encoding="utf-8") as f:
        return json.load(f)["data"]

vocab = load("vocabulary")
excerpts = {e["excerpt_id"]: e for e in load("excerpts")}
probes = load("probes_v2")

probe = probes[0]
print(probe["target_word_ortho"], probe["same_category_word_ortho"], probe["thematic_foil_word_ortho"])
print(excerpts[probe["target_excerpt_id"]]["text_phonemic_prosody_bert"])
```

All files are UTF-8 encoded and contain IPA.

## Licence and source data

This repository is released under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/); see [`LICENSE`](LICENSE). In short, you may share and adapt the data for non-commercial purposes, provided you give appropriate credit and release any adaptations under the same licence.

The licence follows from the source data. The excerpts in `semantic_benchmark_dataset/excerpts.json` are verbatim transcripts from the [CHILDES](https://childes.talkbank.org/) database, obtained through the BabyLM development split. TalkBank licenses its data under CC BY-NC-SA 3.0 and its [ground rules](https://talkbank.org/share/rules.html) preclude use in commercial products, including commercial language models. Copyright in the transcripts remains with the original CHILDES contributors. The excerpts come from 34 CHILDES corpora, which are listed, with their excerpt counts, in [`semantic_benchmark_dataset/README.md`](semantic_benchmark_dataset/README.md). If you use the excerpts, please cite the CHILDES database and the individual corpora, following the citation given on each corpus's TalkBank page:

> MacWhinney, B. (2000). *The CHILDES Project: Tools for Analyzing Talk* (3rd ed.). Mahwah, NJ: Lawrence Erlbaum Associates.

The real words in the lexical decision set, and the vocabularies from which the phonotactic models were estimated, are drawn from the [BabyLM 2025](https://babylm.github.io/) training corpus.

## Citation

```bibtex
@inproceedings{ku2026prosodic,
  title     = {Prosodic Structure as a Critical Component in Phonemic Language Modelling at Baby{LM} Scale},
  author    = {Bill K. S. Ku and Janet B. Pierrehumbert},
  booktitle = {EMNLP 2026 Workshop: BabyLM},
  year      = {2026}
}
```

This entry will be updated with the ACL Anthology reference once the proceedings are published.

## Contact

Questions and issues are welcome through the GitHub issue tracker.

# Semantic Benchmark Dataset

Stimuli for the two semantic tasks of the paper: concept boundary discrimination (CBD) and semantic category induction (SCI). Both use 68 CDI nouns in six categories, presented in 2,020 CHILDES excerpts rendered in every condition's surface form. The tasks and metrics are described in Section 4.2 and Appendix E of the paper; see the [top-level README](../README.md) for the paper and licence.

## Files

| File | Contents |
|---|---|
| `vocabulary.json` | The 68 target words |
| `excerpts.json` | 2,020 excerpts, 30 per word (10 for *stroller*) |
| `probes_v2.json` | 300 CBD probes |
| `build_manifest_v2.json` | Build parameters, seed and source file hashes |

Each file is JSON of the form `{"schema_version": ..., "schema": ..., "data": [...]}`.

## `vocabulary.json`

| Field | Description |
|---|---|
| `word_id` | Identifier, e.g. `animal_000` |
| `word_ortho` | The word |
| `category` | `ANIMAL`, `FOOD`, `BODY_PART`, `CLOTHING`, `VEHICLE` or `HOUSEHOLD` |
| `pos` | Part of speech (all nouns) |
| `corpus_freq_ortho` | Occurrences in the 10M orthographic training corpus |
| `frequency_band` | `HIGH` (100 or more occurrences) or `MED` (10 to 99) |
| `split` | `FAMILIAR` for all words (all occur in training) |

## `excerpts.json`

Each excerpt is up to seven consecutive turns from one CHILDES transcript in the BabyLM 2025 development split, around a turn containing the target word. Excerpts mentioning a target word from another category, or a category label, were excluded.

| Field | Description |
|---|---|
| `excerpt_id` | Identifier, e.g. `ex_animal_000_05` |
| `word_id`, `target_word_ortho`, `target_category` | The target word |
| `source_file`, `source_line`, `source_session` | BabyLM file, line of the anchor turn, and original CHILDES transcript path |
| `utterances`, `anchor_index` | The turns (`speaker`, `text`) and the index of the turn containing the target |
| `n_utterances`, `n_tokens_ortho` | Number of turns and words |
| `target_token_position_ortho` | Word position of the target in the orthographic text |
| `same_category_co_occurrences` | Other same-category target words in the excerpt (allowed) |
| `register_flag`, `contamination_check` | Source register and filter status |
| `text_ortho` | The turns joined with spaces (Ortho) |
| `text_phonemic_stripped` | P-Goriely rendering |
| `text_phonemic_break` | P-Breaks rendering |
| `text_phonemic_prosody_bert` | Prosody-NN rendering |
| `text_phonemic_punc`, `text_phonemic_granular`, `text_phonemic_prosody_heuristic` | Renderings for conditions not evaluated in the paper |

Each turn was rendered with the same pipeline that built that condition's training corpus.

## `probes_v2.json`

Each probe names four excerpts: one of the target, one of a different word from the same category, one of the target's thematic foil, and one of a word from an unrelated category.

| Field | Description |
|---|---|
| `probe_id` | Identifier |
| `target_word_ortho`, `target_category`, `target_excerpt_id` | Target |
| `same_category_word_ortho`, `same_category_excerpt_id` | Same-category alternative |
| `thematic_foil_word_ortho`, `thematic_foil_category`, `thematic_foil_relation`, `thematic_foil_excerpt_id` | Thematic foil and its relation to the target |
| `unrelated_foil_word_ortho`, `unrelated_foil_category`, `unrelated_foil_excerpt_id` | Unrelated foil |

## Note on locating the target

The paper uses target-anchored representations. In the phonemic renderings, which have no word boundaries, our code locates the target by searching for the token sequence of the target phonemised in isolation, and falls back to the mean over the whole excerpt when BPE has merged the target with a neighbouring word.

## Source corpora and attribution

The excerpts are verbatim transcripts from [CHILDES](https://childes.talkbank.org/), redistributed under TalkBank's [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) licence (see [`LICENSE`](../LICENSE)); copyright remains with the original contributors, and the [TalkBank ground rules](https://talkbank.org/share/rules.html) preclude commercial use. If you use them, please cite the CHILDES database:

> MacWhinney, B. (2000). *The CHILDES Project: Tools for Analyzing Talk* (3rd ed.). Mahwah, NJ: Lawrence Erlbaum Associates.

and the individual corpora, using the reference on each corpus's page in the TalkBank indexes for [North American English](https://talkbank.org/childes/access/Eng-NA/), [British English](https://talkbank.org/childes/access/Eng-UK/) and [African American English](https://talkbank.org/childes/access/Eng-AAE/). The 34 corpora are listed below as named in the BabyLM source paths; `source_session` gives each excerpt's full transcript path.

| Collection | Corpus | Excerpts |
|---|---|---|
| North American English (`Eng-NA`) | Brown | 733 |
| North American English (`Eng-NA`) | MacWhinney | 233 |
| North American English (`Eng-NA`) | HSLLD | 215 |
| North American English (`Eng-NA`) | TD | 164 |
| North American English (`Eng-NA`) | Suppes | 97 |
| North American English (`Eng-NA`) | Gelman | 77 |
| North American English (`Eng-NA`) | Gathercole | 44 |
| North American English (`Eng-NA`) | EllisWeismer | 43 |
| North American English (`Eng-NA`) | Valian | 43 |
| North American English (`Eng-NA`) | Brent | 34 |
| North American English (`Eng-NA`) | Braunwald | 29 |
| North American English (`Eng-NA`) | Hall | 27 |
| North American English (`Eng-NA`) | Snow | 24 |
| North American English (`Eng-NA`) | NewmanRatner | 23 |
| North American English (`Eng-NA`) | Haggerty | 20 |
| North American English (`Eng-NA`) | Gleason | 13 |
| North American English (`Eng-NA`) | Soderstrom | 13 |
| North American English (`Eng-NA`) | Gillam | 11 |
| North American English (`Eng-NA`) | Kuczaj | 8 |
| North American English (`Eng-NA`) | Morisset | 6 |
| North American English (`Eng-NA`) | NewEngland | 6 |
| North American English (`Eng-NA`) | Feldman | 4 |
| North American English (`Eng-NA`) | Warren | 3 |
| North American English (`Eng-NA`) | Sawyer | 2 |
| British English (`Eng-UK`) | MPI-EVA-Manchester | 43 |
| British English (`Eng-UK`) | Thomas | 16 |
| British English (`Eng-UK`) | Edinburgh | 14 |
| British English (`Eng-UK`) | Forrester | 7 |
| British English (`Eng-UK`) | Manchester | 6 |
| British English (`Eng-UK`) | Sekali | 5 |
| British English (`Eng-UK`) | Wells | 3 |
| British English (`Eng-UK`) | Lara | 2 |
| African American English (`Eng-AAE`) | Hall | 48 |
| African American English (`Eng-AAE`) | DSLT | 4 |

# Lexical Decision Dataset

4,129 real word / pseudoword pairs, phonotactically controlled in IPA space. A model is correct on a pair if it assigns the real word a higher pseudo-log-likelihood than the pseudoword. Construction, filtering and scoring are described in Section 4.1 and Appendices C and D of the paper; see the [top-level README](../README.md) for the paper and licence.

## Files

| File | Contents |
|---|---|
| `eval_ortho.csv`, `eval_ortho_100M.csv` | Ortho pairs (spellings; the 10M file also has IPA columns) |
| `eval_p_goriely.csv`, `eval_p_goriely_100M.csv` | P-Goriely pairs (IPA) |
| `eval_p_breaks.csv`, `eval_p_breaks_100M.csv` | P-Breaks pairs (IPA) |
| `eval_prosody_NN.csv`, `eval_prosody_NN_100M.csv` | Prosody-NN pairs (IPA) |
| `contamination_stats.json` | Items removed by Filter A and Filter B |
| `real_words_ipa.json` | IPA forms of the full real-word candidate pool (82,548 types) |
| `pseudowords_ipa.json` | IPA forms of all pseudoword candidates that passed Filter B (27,171) |
| `*.png` | Score distributions of the real words and pseudowords in the set, under orthographic letter n-gram models |

All eight CSVs contain the same pairs in the same row order. Use the file matching the model's condition and scale.

## Columns

| Column | Description |
|---|---|
| `real_word`, `fake_word` | The real word and the pseudoword: lowercase spelling in the Ortho files, eSpeak-NG IPA in the phonemic files |
| `category` | `LexicalMemory`, `Composition` or `Inverted` |
| `real_score`, `fake_score` | Witten-Bell triphone log-probabilities. In the Ortho files these are the P-Goriely scores used for pairing; in the phonemic files, the same IPA forms scored under that condition's own model |
| `length` | Length of the real word in IPA phones (pairs are matched on this) |
| `score_diff` | `abs(real_score - fake_score)` for standard pairs, `fake_score - real_score` for Inverted pairs |
| `real_word_ipa`, `fake_word_ipa` | IPA forms (`eval_ortho.csv` only) |
| `real_word_tokens`, `fake_word_tokens` | BPE tokens per item under that condition's tokeniser |

## Categories

Inverted always has 2,000 pairs. The split of the remaining 2,129 standard pairs depends on whether the real word is a single token in that model's BPE vocabulary:

| Condition | 10M LexicalMemory / Composition | 100M LexicalMemory / Composition |
|---|---|---|
| Ortho | 967 / 1,162 | 1,067 / 1,062 |
| P-Goriely | 485 / 1,644 | 908 / 1,221 |
| P-Breaks | 656 / 1,473 | 967 / 1,162 |
| Prosody-NN | 642 / 1,487 | 966 / 1,163 |

## Note on the Ortho files

Because every condition is tested on the same items, which are matched in IPA space, orthotactic likelihood is not fully controlled for Ortho. For example, 43 pseudoword spellings contain accented letters (such as *barvé*), a cue visible only to the Ortho condition.

# Stellasaurus Rule Explorer

Interactive explorer for the Stellasaurus hierarchical phonetic label refinement pipeline on IPAPack++ (86 languages, 1,917,459 training utterances).

Live site: [https://zwycl.github.io/stellasaurus-rules/](https://zwycl.github.io/stellasaurus-rules/)

* **Group Rules (3,247 proposals):** 399 accepted (385 applied, 14 withheld English vowel rules), 697 rejected (669 feature test, 28 Praat check), 400 excluded (396 CTC-midpoint duration rules, 4 closer-review outliers), 1,086 undecided, 606 untestable, and 59 spelling/policy entries, with 4,034 playable word clips and before/after IPA diffs.
* **Probabilistic & Graph-CTC (903 calibrated contrasts):** nested pooling hierarchy ($M_0$ Language to $M_3$ Speaker) and top audio-conditioned contrasts (`832,107` confident rewrites, `3,150,901` retained Graph-CTC alternative positions).
* **Notation Conventions (64 rules):** cross-lingual policy standardizations.

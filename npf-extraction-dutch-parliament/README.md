# NPF Extraction from Dutch Parliamentary Migration Debates

Replication package for *Extracting Narrative Policy Framework Components from Dutch
Parliamentary Migration Debates Using Large Language Models*. Evaluates GPT-5.4-mini's
ability to extract Narrative Policy Framework (NPF) components — character roles (hero,
villain, victim), plot (Stories of Change, causality), and policy solution — from Dutch
Tweede Kamer migration debates, under zero-shot/few-shot prompting and with/without
speaker metadata.

## Repository structure

All files sit in a single flat folder — every notebook loads its inputs by filename
only (e.g. `pd.read_csv("immigration_corpus_2022.csv")`), with no folder path, so
nothing should be nested in subfolders or it will fail to find its data.

```
.
├── corpus_construction.ipynb            # ParlaCAP-NL -> filtered 163-segment corpus
├── immigration_corpus_2022.csv          # output of corpus_construction.ipynb
├── annotation_sampling.ipynb            # stratified 40-segment sample for IAA
├── train_dev_test_split.ipynb           # merges annotations.json, then 20/20/123 split
├── split_train.xlsx
├── split_dev.xlsx
├── split_test.xlsx
├── npf_stakeholder_taxonomy.ipynb       # inductive derivation of the 10-category
│                                        #   stakeholder taxonomy (Appendix B, Table B1)
├── annotations.json                     # gold-standard annotations, 163 segments
├── stage1_zeroshot.ipynb
├── stage1_zeroshot_dev.ipynb
├── stage1_zeroshot_metadata.ipynb
├── stage1_fewshot.ipynb
├── stage1_fewshot_dev.ipynb
├── stage1_fewshot_metadata.ipynb
├── stage2_zeroshot.ipynb
├── stage2_zeroshot_metadata.ipynb
├── stage2_fewshot.ipynb                 # covers both metadata and no-metadata conditions
├── stage1_zeroshot_output.xlsx
├── stage1_zeroshot_metadata_output.xlsx
├── stage1_fewshot_3ex_output.xlsx
├── stage1_fewshot_3ex_metadata_output.xlsx
├── stage2_zeroshot_output.xlsx
├── stage2_zeroshot_metadata_output.xlsx
├── stage2_fewshot_output.xlsx
├── stage2_fewshot_metadata_output.xlsx
├── analysis_complete.ipynb              # all F1/McNemar/IAA/crosstab results in the thesis
├── requirements.txt
└── README.md
```

## Setup

```bash
python -m venv venv
source venv/bin/activate          # venv\Scripts\activate on Windows
pip install -r requirements.txt
```

Extraction notebooks call the OpenAI API and expect an `OPENAI_API_KEY` environment
variable (e.g. via a local `.env` file, gitignored, or `export OPENAI_API_KEY=...`).
Re-running them will incur API costs and is not required to reproduce the thesis's
results — the model outputs are already saved as the `*_output.xlsx` files;
`analysis_complete.ipynb` reads those directly and needs no API key. Re-running
extraction will not reproduce bit-identical outputs even at temperature 0, since the
OpenAI API does not guarantee determinism across calls.

## Reproducing the analysis

Running `analysis_complete.ipynb` end to end against the eight `*_output.xlsx` files
regenerates every quantitative result in the thesis (Table 1, Tables A1–A6, all
McNemar tests, entity and cross-tabulation analyses). It does not require an API key.

The full pipeline, in order, is:

1. **`corpus_construction.ipynb`** — filters ParlaCAP-NL (Dutch Tweede Kamer,
   Immigration topic, 2022) down to 163 speaker-debate segments, saved as
   `immigration_corpus_2022.csv`. Requires the raw ParlaCAP-NL release, not included
   here due to size (see Data below).
2. **Manual annotation** (no associated code): all 163 segments were annotated by the
   thesis author against the codebook in Appendix B, recorded in `annotations.json`.
3. **`annotation_sampling.ipynb`** — draws a stratified 40-segment sample from
   `immigration_corpus_2022.csv` for the inter-annotator agreement check (Table A7).
   The sample carries no annotation values, since it is meant to be filled in
   independently by the second annotator.
4. **`train_dev_test_split.ipynb`** — merges the gold-standard annotations from
   `annotations.json` onto the corpus, then splits the 163 segments into 20 training /
   20 development / 123 test segments, stratified on party orientation and status.
5. **`npf_stakeholder_taxonomy.ipynb`** — derives the 10-category domain-specific
   stakeholder taxonomy (Appendix B, Table B1) inductively, following Otmakhova &
   Frermann's (2025) two-step procedure: entity-type extraction per segment, then
   clustering into named categories.
6. **`stage1_*.ipynb`** and **`stage2_*.ipynb`** — run the two-stage NPF extraction
   prompts (character roles, then plot/policy solution) across the four
   zero-shot/few-shot × metadata conditions, evaluated against the human gold standard
   from `annotations.json`. The `*_dev.ipynb` notebooks document development-set
   prompt iteration, including the selection of the few-shot example count; because
   example configurations were edited in place during manual tuning, they reflect
   snapshots of intermediate states rather than a saved comparison across every
   condition tested.
7. **`analysis_complete.ipynb`** — computes all results reported in the thesis.

## Data and licensing

The corpus is drawn from **ParlaCAP 1.0** (an extension of ParlaMint 5.0), licensed
under CC BY 4.0 (DOI: `10.23669/1ZTELP`). The raw ParlaCAP-NL release is not
redistributed here; download it from the source DOI and place it alongside
`corpus_construction.ipynb` to regenerate the corpus from scratch. The eight
`*_output.xlsx` files are derived outputs (model predictions alongside the human gold
standard) and are included for direct reproducibility of the thesis's reported
figures.

`annotations.json` contains the full 163-segment gold-standard annotation, produced
entirely by the thesis author. The raw 40-segment second-annotator file used for the
inter-annotator agreement calculation in Table A7 is **not included**, pending consent
from that annotator; the resulting κ values are reported in the thesis itself.

Note on reproducing the split exactly: `split_train.xlsx`, `split_dev.xlsx`, and
`split_test.xlsx` are provided directly and are what every downstream notebook reads,
guaranteeing exact reproducibility of the thesis's results. Re-deriving the split from
`immigration_corpus_2022.csv` via `train_dev_test_split.ipynb` is expected to match but
is not guaranteed bit-for-bit, since `sklearn.train_test_split` with a fixed
`random_state` depends on row order as well as row content.

## Model and GenAI use

All extraction was performed with `gpt-5.4-mini-2026-03-17` at temperature 0, five runs
per condition with majority voting (see §3.4). Claude (Sonnet 4.6) was used as a coding
assistant throughout — for notebook construction and debugging, prompt refinement, and
building the analysis notebook — per the GenAI statement in Appendix D. All generated
code was reviewed and tested before use.

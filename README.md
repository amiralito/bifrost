# Bifrost Wiki & Score Explorer

Static interactive wiki and score explorer for the **Bifrost** AlphaFold 3 v3.0.1 screen of **2,811 plant NLR integrated domains** (panels ID1–ID3) against **373 pathogen and pest proteins** (panels E1–E4, V1), covering all **757,597** pairwise predictions across 13 screening sets.

Designed as a zero-backend static web app (~12.9 MB total data bundle; largest file 2.13 MB) ready to host directly on GitHub Pages (e.g., `https://amiralito.github.io/bifrost/`).

## Features

- **Input Panels & Exploratory Figures (`#/panels`)** — dedicated introduction to the NLR ID panels (ID1–ID3) and pathogen/pest panels (E1–E4, V1) with zoomable manuscript figures and interactive score distributions.
- **Full 757,597-pair Score Explorer (`#/explorer`)** — ranks all predictions across the 13 columnar binary score tables (`data/scores/*.bin.gz`) with instant top-hit preview while binary sets stream in. Cross-synced faceted filtering across panels, taxonomy, InterPro categories/entries, NLR classes, custom numeric score ranges, interface contacts, and scoring status (`Scored`, `ipSAE failed`, `Missing scores`).
- **Complete ipSAE & interface subscores** — primary `ipSAE_min` plus `ipSAE_max`, `ipSAE_mean`, directional `asym_A` (ID→Pathogen) & `asym_B` (Pathogen→ID), `ipSAE_d0dom` (min/max), `ipSAE_d0chn` (min/max), `ipTM_af`, `ipTM_d0chn`, `pDockQ`, `pDockQ2` (min/max), `LIS` (min/mean), and interface contact counts (`dist1`, `dist2`, `nres1`, `nres2`).
- **Wiki-style protein, domain & pair pages** — deep-linkable URLs (`#/id/<name>`, `#/pathogen/<name>`, `#/domain/<IPR>`, `#/pair/<SET>/<job_num>`), solid-filled NLRtracker parent NLR architecture schematics, **Most similar sequence in Bifrost** paralog/ortholog cards with pairwise BLOSUM62 alignments, excised ID + highlighted full-length parent NLR sequences, and one-click FASTA/CSV/TSV downloads.
- **Direct Harvard Dataverse bridge** — every pair opens a dedicated Pair Detail page (`#/pair/<SET>/<job_num>`) with primary interface metrics, concise subscores, partner links, AF3 JSON input generator, dataset DOI, archive member path, and copy-paste `zstd`/`tar` extraction and multi-seed `make_af3_inputs.py` commands.
- **Tools (`#/heatmap` & `#/search`)** — interactive **Custom Heatmap** builder (search, InterPro/species/virus group add, pasted lists, neutral example matrix, paralog/ortholog comparison links, hierarchical clustering, multiple metrics/palettes, SVG/PNG/TSV export) and client-side BLOSUM62 Smith-Waterman & motif **Sequence Search**.

## Preview Locally

Because browsers restrict `fetch()` on `file://` URLs, serve `paper/wiki` with any static HTTP server:

```bash
cd paper/wiki
python3 -m http.server 8000
# Open http://localhost:8000
```

## Deploy to `amiralito.github.io`

All asset and data paths are relative (`./data/...`, `./js/...`, `./css/...`), so the folder can be placed at any subpath inside your GitHub Pages repository (no build step or Git LFS required):

```bash
# Example: host at https://amiralito.github.io/bifrost/
rsync -av --exclude 'scripts/' --exclude '.DS_Store' paper/wiki/ \
  /path/to/amiralito.github.io/bifrost/
cd /path/to/amiralito.github.io
git add bifrost/
git commit -m "Add Bifrost Wiki & Score Explorer"
git push
```

## Regenerating the Data Bundle

If upstream tables in `paper/data/tables/` or `paper/deposit/` change, rebuild `data/` using Python 3 (standard library only):

```bash
python3 paper/wiki/scripts/build_wiki_data.py
```

## Disclaimers & Terms

- **Version:** AlphaFold 3 v3.0.1 (1 seed × 5 diffusion samples; top-ranked model scored with `ipsae.py` at 10 Å PAE / 10 Å distance cutoffs).
- **Reproducibility:** Predictions may differ across AlphaFold 3 versions; verify reproducibility with independent seeds before relying on individual models.
- **Terms of Use:** Structural models deposited on Harvard Dataverse are subject to the [AlphaFold 3 Output Terms of Use](https://github.com/google-deepmind/alphafold3/blob/main/OUTPUT_TERMS_OF_USE.md).

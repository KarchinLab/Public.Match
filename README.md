# Public.Match

**Hackathon Project** | TCR Repertoire Analysis

---

## The Problem

T-cell receptor (TCR) repertoires from cancer patients contain valuable signals — but identifying which TCRs are "public" (shared across individuals and described in curated databases) requires tools that are tightly coupled to a single database. **TCRMatch**, for example, only queries IEDB. Researchers working with VDJdb, McPAS-TCR, or custom epitope databases have no unified solution.

## Our Idea

**Public.Match** is a generalized TCR public-sequence matching tool that:

- Accepts patient TCR repertoires (CDR3α/β sequences) as input
- Searches across eight curated databases — **IEDB**, **CEDAR**, **VDJdb**, **McPAS-TCR**, **10x Genomics pMHC**, **MixTCRpred**, **BATCAVE** and **NeoTCR**
- Returns matched public TCRs with epitope annotations, HLA restrictions, and match scores
- Is built with **Claude Code**, using AI-assisted development to rapidly prototype and extend the tool during the hackathon

Think of it as TCRMatch — but database-agnostic.

## Why It Matters

| Today | With Public.Match |
|---|---|
| Run TCRMatch → IEDB only | Single query → 8 databases (IEDB, CEDAR, VDJdb, McPAS, 10x, …) |
| Manual format conversion per DB | Unified input/output schema |
| No cross-database deduplication | Merged, ranked hits across all sources |

Identifying public TCRs that recognize known epitopes helps distinguish **antigen-specific** from **bystander** T cells — a key step in spatial immunology pipelines like our own [Soleil](https://github.com/Marcus-Mendes) engagement scoring framework.

## How It Works

1. **Unified database schema.** Each source database has its own parser (`public_match/parsers/`) that filters to human entries, validates CDR3 amino-acid strings, deduplicates, and maps records to a common format.
2. **TCRMatch-style scoring, any database.** Queries are scored against every reference CDR3 with a normalized BLOSUM62 score (as in TCRMatch), Levenshtein edit distance, or exact matching.
3. **Two front ends.** A command-line tool for batch runs and a Streamlit web app for interactive searches.
4. **Built with Claude Code** as a co-developer for parsing, format edge cases, and testing.

## Databases

Eight databases are searched by default. Entry counts are what is actually searched in beta-chain mode, after filtering and deduplication (raw files are larger). See [DATABASES.md](DATABASES.md) for per-database filtering rules and raw vs. loaded counts.

| `--db` key | Database | Entries searched (β) | CDR3α | CDR3β | Epitope | HLA | Folder |
|---|---|---|---|---|---|---|---|
| `iedb` | [IEDB](https://www.iedb.org/) | 163,794 | ✓ | ✓ | ✓ | ✓ | `Databases/IEDB/` |
| `vdjdb` | [VDJdb](https://vdjdb.cdr3.net/) | 87,590 | ✓ | ✓ | ✓ | ✓ | `Databases/VDJdb/` |
| `cedar` | [CEDAR](https://cedar.iedb.org/) (cancer epitopes) | 41,401 | ✓ | ✓ | ✓ | ✓ | `Databases/CEDAR/` |
| `mcpas` | [McPAS-TCR](https://friedmanlab.weizmann.ac.il/McPAS-TCR/) | 29,649 | ✓ | ✓ | ✓ | ✓ | `Databases/McPAS/` |
| `10x` | [10x Genomics pMHC (Dcode)](https://www.10xgenomics.com/) | 18,561 | ✓ | ✓ | ✓ (55 pMHC) | ✓ | `Databases/10xDcode/` |
| `mixtcrpred` | [MixTCRpred](https://github.com/GfellerLab/MixTCRpred) | 6,875 | ✓ | ✓ | ✓ (146 pMHC) | ✓ | `Databases/MixTCRpred/` |
| `neotcr` | NeoTCR (neoantigen-reactive TCRs) | 916 | ✓ | ✓ | ✓ | ✓ | `Databases/NeoTCR/` |
| `batcave` | [BATCAVE](https://github.com/meyer-lab-cshl/BATMAN-paper) | 60 | ✓ | ✓ | ✓ | ✓ | `Databases/BATCAVE/` |
| | **Total** | **348,846** | | | | | |

`tenx` is still accepted as an alias for `10x`.

**Notes**

- **VDJdb:** the parser prefers the full export at `Databases/VDJdb/vdjdb_extracted/VDJdb_05302026.tsv`. That file is git-ignored (too large), so a fresh clone falls back to the committed `vdjdb.slim.txt`. The full export gives somewhat more entries.
- **BATCAVE:** the raw files hold ~25k TCR–peptide mutational-scan measurements, but only native (unmutated) peptides with activity are kept, leaving ~60 entries.
- **OTS** ([Observed TCR Space](https://opig.stats.ox.ac.uk/webapps/ots/), 1.63M paired αβ sequences, publicness only) is **not searched yet**. There is no parser, only download instructions in `Databases/OTS/README.md`.

### Output schema

Every database is mapped to the same record fields:

```
cdr3b       CDR3 amino acid sequence of the beta chain
cdr3a       CDR3 amino acid sequence of the alpha chain (where available)
epitope     Epitope peptide sequence
antigen     Source antigen / protein
pathogen    Source organism, pathogen or disease
HLA         MHC/HLA restriction (e.g. HLA-A*02:01)
source_db   Database of origin
```

V/J gene calls are not currently carried through.

### Updating databases

```bash
python scripts/update_databases.py --list          # show what can be updated
python scripts/update_databases.py                 # update all auto-updatable DBs
python scripts/update_databases.py --db vdjdb mcpas
```

VDJdb, McPAS-TCR, MixTCRpred and BATCAVE download automatically; `10x` re-runs the reshape step (`scripts/reshape_10x_dcode.py`). IEDB and CEDAR must be exported by hand (from the [IEDB receptor search](https://www.iedb.org/receptor_search.php) and [CEDAR](https://cedar.iedb.org)) and saved as `Databases/IEDB/iedb.xlsx` and `Databases/CEDAR/cedar.xlsx`. NeoTCR is a static 2022 snapshot. `--list` prints the steps for each database that has to be updated by hand.

**After updating any database, delete the reference cache** (see [Reference cache](#reference-cache)) so the web app picks up the new data.

### Databases on the roadmap

| Database | Entries | Notes |
|---|---|---|
| [OTS](https://opig.stats.ox.ac.uk/webapps/ots/) | 1.63M paired αβ | Download instructions in `Databases/OTS/`; parser not yet written |
| [TCRdb 2.0](https://guolab.wchscu.cn/TCRdb2/) | ~700M sequences | Broad clinical coverage; no epitope labels |
| [STCRDab](http://opig.stats.ox.ac.uk/webapps/stcrdab/) | ~1,000 | 3D structural data from PDB |
| [PIRD](https://db.cngb.org/pird/) | large | Pan Immune Repertoire Database; China National GeneBank |
| [ePytope-TCR datasets](https://www.cell.com/cell-genomics/fulltext/S2666-979X(25)00202-2) | 21 datasets / 762 epitopes | 2025 benchmarking collection on Zenodo |

## Installation

```bash
git clone https://github.com/KarchinLab/Public.Match
cd Public.Match
conda env create -f environment.yml
conda activate public-match
pip install -e .
```

`pip install -e .` installs the `public_match` package and a `public-match` command. **Run both the command-line tool and the web app from the repo root**, because database files are found by paths relative to the current directory (`Databases/...`).

## Web App

Two Streamlit interfaces are included. Launch either from the repo root:

```bash
conda activate public-match
streamlit run app_v2.py     # current interface
streamlit run app.py        # original interface
```

Then open http://localhost:8501.

In the app you can:

- Choose **CDR3β only**, **CDR3α only**, or **Paired α + β** mode
- Paste sequences (FASTA, or one per line) or upload a file, or click **Load example →** to load the bundled example inputs
- Tick which databases to search
- Choose the matching method and threshold
- View summary metrics (total matches, queries with hits, unique epitopes, databases hit) and a chart, then **download results as CSV**

**Notes**

- The first beta-chain search builds the [reference cache](#reference-cache), so it takes longer. Alpha and paired searches always load from the source files.
- By default Streamlit listens on all network interfaces, so other machines on your network can reach the app. To restrict it to your own machine:
  `streamlit run app_v2.py --server.address localhost`
- Use `--server.port 8502` to change the port.

## Command-Line Usage

All examples assume you are in the repo root. `public-match` and `python -m public_match` are interchangeable.

### Beta chain (default)

```bash
public-match --input example_input.fasta
```

### Alpha chain

```bash
public-match --input example_input_alpha.fasta --chain alpha
```

### Paired αβ: two FASTA files (matched by sequence name)

```bash
public-match --input example_input_paired_beta.fasta \
  --input-alpha example_input_paired_alpha.fasta --chain paired
```

In paired mode, both chains must independently pass the threshold, and the reported score is the mean of the two.

### Paired αβ: single TSV/CSV with both columns

```bash
public-match --input repertoire.tsv --chain paired
# explicit column names if auto-detection fails:
public-match --input repertoire.tsv --chain paired \
  --seq-col cdr3_beta --alpha-col cdr3_alpha
```

### Supported input formats

| Format | Detection | Notes |
|---|---|---|
| FASTA | `.fasta`, `.fa`, `.faa`, `.fas`, or file starts with `>` | Header (up to first space) is the query name |
| AIRR rearrangement TSV | `.tsv` with `cell_id`, `v_call`, `junction_aa`, `productive` columns | Productive rows only; TRA/TRB chains paired per `cell_id` (e.g. 10x Cell Ranger AIRR output) |
| Generic TSV/CSV | other `.tsv`/`.csv`/`.txt` | CDR3 and ID columns auto-detected (`cdr3b`, `cdr3_beta`, `junction_aa`, `cdr3`, …); override with `--seq-col`, `--alpha-col`, `--name-col` |

### Select specific databases

```bash
public-match --input example_input.fasta --db iedb vdjdb mcpas 10x
```

Available databases: `iedb`, `vdjdb`, `mcpas`, `10x`, `mixtcrpred`, `batcave`, `neotcr`, `cedar` (default: all).

### Matching methods and thresholds

```bash
# BLOSUM62-normalised score (default, 0–1; 0.97 = near-exact match)
public-match --input example_input.fasta --method blosum --threshold 0.97

# Edit distance (integer; 1 = one substitution, insertion or deletion allowed)
public-match --input example_input.fasta --method edit --threshold 1

# Exact match only
public-match --input example_input.fasta --method exact
```

| Method | Score | Lengths compared | Use when |
|---|---|---|---|
| `blosum` | BLOSUM62(q,r) / √(BLOSUM62(q,q)·BLOSUM62(r,r)), as in TCRMatch | **Same length only** | Default; finds conservative substitutions |
| `edit` | Levenshtein distance | Any | You also want hits that differ by an insertion or deletion |
| `exact` | Identity | Same | Strict public-clone lookup |

`blosum` never matches CDR3s of different lengths. A sequence one residue longer or shorter than a database entry is only found with `--method edit`.

### Custom database

```bash
public-match --input example_input.fasta --custom-db my_db.csv
# specify the CDR3β column if it differs from the defaults:
public-match --input example_input.fasta --custom-db my_db.tsv \
  --custom-db-cdr3-col junction_aa
```

### Output

Results are written to `public_match_results.csv` by default (git-ignored). Use `--output` to change the path:

```bash
public-match --input example_input.fasta --output results/my_run.csv
```

Output columns depend on the chain mode. Each row is one query–reference hit:

| Mode | Columns |
|---|---|
| beta | `query_name, query_cdr3b, cdr3b, score, epitope, antigen, pathogen, HLA, source_db` |
| alpha | `query_name, query_cdr3a, cdr3a, score, epitope, antigen, pathogen, HLA, source_db` |
| paired | `query_name, query_cdr3a, query_cdr3b, cdr3a, cdr3b, score, epitope, antigen, pathogen, HLA, source_db` |

A single public CDR3 can produce many rows, one per (epitope, database) record. Some databases, such as VDJdb, include mutational-scan variants of the same epitope.

### All options

```
public-match --help

  --input/-i PATH          Input file: FASTA, AIRR TSV, or tabular (TSV/CSV)
  --output/-o PATH         Output CSV (default: public_match_results.csv)
  --db DB [DB ...]         Databases to search (default: all)
  --method {blosum,edit,exact}  Matching method (default: blosum)
  --threshold FLOAT        Min BLOSUM score, or max edit distance (default: 0.97)
  --chain {beta,alpha,paired}   Chain mode (default: beta)
  --seq-col COL            CDR3β column in tabular input
  --alpha-col COL          CDR3α column in tabular input
  --name-col COL           ID column in tabular input
  --input-alpha PATH       CDR3α FASTA for paired mode
  --custom-db PATH [PATH ...]  Custom database file(s)
  --custom-db-cdr3-col COL     CDR3β column in custom DB
```

## Example Data

| Input | Mode | Sample output |
|---|---|---|
| `example_input.fasta` | beta | `example_results.csv` |
| `example_input_alpha.fasta` | alpha | `example_results_alpha.csv` |
| `example_input_paired_beta.fasta` + `example_input_paired_alpha.fasta` | paired | `example_results_paired.csv` |
| `TestData.fasta` | beta | (18 CDR3β sequences for testing) |

The sample outputs were made with an earlier version of the databases. Current runs return more matches, because the databases have grown.

`example_input.fasta` includes `GILGFVFTL` (cell_002), an influenza M1 epitope peptide rather than a CDR3, as a negative control. It should return no matches.

## Reference Cache

The web app saves all beta-chain reference entries to `Databases/reference_cache.parquet` on first use, so later searches start quickly. The file is git-ignored. **Delete it whenever database files or parsers change**, otherwise the app keeps serving the old data:

```bash
rm Databases/reference_cache.parquet
```

The command-line tool always reads the source files and does not use the cache.

## Project Layout

```
public_match/
  cli.py            command-line interface
  database.py       database registry, loading, reference cache
  matcher.py        exact / BLOSUM62 / edit-distance matching
  parsers/          one parser per source database (+ custom.py)
app.py, app_v2.py   Streamlit web apps
scripts/            database update and 10x reshape scripts
Databases/          reference database files (see DATABASES.md)
```

---

## Hackathon Deliverable

A working command-line tool and web app that take a CDR3 repertoire (β, α or paired αβ) and return matched public TCRs from eight databases, with a unified output format and match score.

---

*Built at Hackathon · 2026 · with Claude Code*

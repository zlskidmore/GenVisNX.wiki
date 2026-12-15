**TL;DR.** List your samples in one CSV, list your callers' files in a few more, run one command per data type,
then open the app. Your data never leaves your computer.

Just want to look around? [[Run the Demo|Run-the-Demo]] first: it needs none of this.

| | Step | How often |
|---|---|---|
| 1 | [Set up](#1-set-up) | Once |
| 2 | [Get the gene files](#2-get-the-gene-files) | Once |
| 3 | [Describe your samples](#3-describe-your-samples) | Per study |
| 4 | [List your files](#4-list-your-files) | Per study |
| 5 | [Build](#5-build) | Whenever your data changes |
| 6 | [Look](#6-look) | Any time |

The commands are for macOS and Linux. **Every block starts from the `GenVisNX` folder.**

---

## 1. Set up

You need everything on [[Run the Demo|Run-the-Demo]], plus **uv**:

```bash
brew install uv
```

No Homebrew? See [uv's install page](https://docs.astral.sh/uv/getting-started/installation/).

**Why:** the *engine* turns callers' files into small files a browser can open. It's written in Python, and uv fetches
the right Python version and packages for it, without touching anything else on your computer.

Then get the code, if you haven't already:

```bash
git clone https://github.com/zlskidmore/GenVisNX.git
cd GenVisNX
```

And let uv set up the engine:

```bash
(cd engine && uv sync)
```

## 2. Get the gene files

```bash
mkdir -p data/annotation/GRCh38

curl -o data/annotation/GRCh38/gencode.v50.basic.annotation.gtf.gz \
    https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_50/gencode.v50.basic.annotation.gtf.gz

curl -o data/annotation/GRCh38/cytoBand.hg38.txt.gz \
    https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/cytoBand.txt.gz

python3 web/cn-portal/tools/make_annotation.py \
    --gtf data/annotation/GRCh38/gencode.v50.basic.annotation.gtf.gz \
    --cytobands data/annotation/GRCh38/cytoBand.hg38.txt.gz \
    --out web/cn-portal/data/annotation/GRCh38
```

**Why:** the plots draw genes and chromosome bands, and these public files say where they are. It's an 80 MB
download. The demo has its own small copy, for its seven chromosomes only.

**Your data must be on GRCh38 (hg38).** It's the only genome the pages draw.

---

## 3. Describe your samples

Make the folder for your study:

```bash
mkdir -p data/study
```

In it, save a sample sheet called `cohort.csv`, with one row per sample:

```csv
subject_id,sample_id,cancer_type,tissue,sex,purity
SUBJ-0001,SAMP-0001,CRC,primary,XX,0.62
SUBJ-0001,SAMP-0002,CRC,metastasis,XX,0.48
SUBJ-0002,SAMP-0003,Melanoma,primary,XY,
```

- `subject_id` and `sample_id` are required.
- **Every other column becomes a filter** in the app. Use whatever columns you like.
- Include `sex` if you have copy number: without it, gains and losses on chrX and chrY aren't counted.

**Why:** this is the one place that says who is in the study. Everything else is matched to it by `sample_id`.

## 4. List your files

Make one CSV, called a *manifest*, for each type of data you have. Save them in `data/study/` too. For example,
`cn-manifest.csv`:

```csv
sample_id,caller,file
SAMP-0001,cnvkit,/path/to/SAMP-0001.call.cns
SAMP-0002,cnvkit,/path/to/SAMP-0002.call.cns
```

| Manifest | `caller` is | `file` is each sample's |
|---|---|---|
| `cn-manifest.csv` | `cnvkit` or `dragen` | `call.cns` or `cnv.vcf.gz` |
| `mut-manifest.csv` | `vep` | **Somatic** VCF, annotated with VEP |
| `sv-manifest.csv` | `dragen` or `manta` | Structural variant VCF |
| `clonal-manifest.csv` | | Different columns: `subject_id,dir,input`, with one row per subject. `dir` is its PyClone-VI + PhyClone folder; `input` is the file you gave PyClone-VI ([details](https://github.com/zlskidmore/GenVisNX/blob/main/docs/branches/56-clonal-genes.md)) |

- **Only make the ones you have.** The app leaves out the pages for the rest.
- Paths can be absolute, or relative to the manifest. Your files stay where they are.

**Why:** it tells the app who was *tested*, not just who had a result. "20% of samples" means nothing without knowing
20% of how many.

---

## 5. Build

**Run only the blocks for data you have, then always the last one.** Each command checks its input, and stops with a
message if something's wrong.

**Copy number**

```bash
(cd engine && uv run genvisnx-cn ../data/study/cohort.csv ../data/study/cn-manifest.csv \
    --name "My cohort" -o ../web/data/study/cn)
```

**Mutations**

```bash
(cd engine && uv run genvisnx-mut ../data/study/mut-manifest.csv -o ../web/data/study/mut)
```

**Structural variants**

```bash
(cd engine && uv run genvisnx-sv ../data/study/sv-manifest.csv -o ../web/data/study/sv.json)
```

**Clonal architecture** (needs Mutations first: that's where it finds each mutation's gene)

```bash
(cd engine && uv run genvisnx-clonal ../data/study/cohort.csv ../data/study/clonal-manifest.csv \
    --mut ../web/data/study/mut -o ../web/data/study/clonal)
```

**The cohort: always, and always last.** Delete the `--module` lines for data you don't have.

```bash
(cd engine && uv run genvisnx-cohort ../data/study/cohort.csv \
    --module cn=../data/study/cn-manifest.csv \
    --module mut=../data/study/mut-manifest.csv \
    --module sv=../data/study/sv-manifest.csv \
    --module clonal=../web/data/study/clonal/samples.csv \
    --name "My cohort" -o ../web/data/study/cohort.json)
```

**Why last:** it ties your sample sheet to everything above, and it's the file the app looks for to know you have a
study.

## 6. Look

```bash
python3 serve.py
```

Open **<http://localhost:8800>**. It now shows your study instead of the demo, which stays at
<http://localhost:8800/?study=demo>.

Filter on the Cohort page, and the filter follows you to every other page. It's also kept in the address, so a
bookmark brings back the same view.

---

## Keeping your data private

- Git ignores `data/study/` and `web/data/study/`, so the files in them aren't committed by accident. **Keep your
  data there.** Built files are as private as the originals: they hold your samples' mutations.
- `serve.py` answers only your own computer.
- Nothing can check what you *type*. Don't paste real sample IDs into issues, notes or code.

## Something wrong?

| You see | Do this |
|---|---|
| Still the demo | Run the last block in [step 5](#5-build), then reload. It makes `web/data/study/cohort.json` |
| A page is missing from the sidebar | Its `--module` line wasn't in that last block |
| "This study has no … yet" | That data type's block in step 5 hasn't been run |
| No gene names or chromosome bands | Do [step 2](#2-get-the-gene-files) |
| `command not found: uv` | Do [step 1](#1-set-up). Just installed it? Open a new terminal window |

**More detail:** the [README](https://github.com/zlskidmore/GenVisNX#4-how-your-data-gets-in) covers the file formats
and checks in full.

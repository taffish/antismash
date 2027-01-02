# antiSMASH

antiSMASH annotates genomic regions and produces a browsable report.

antiSMASH is developed by the [antiSMASH project](https://antismash.secondarymetabolites.org/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `antismash` · `8.0.4-r2`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/antismash/8.0.4-r2/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/antismash) and [GHCR](https://github.com/taffish/antismash/pkgs/container/antismash).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**antiSMASH 8.0.4** is the standalone Linux amd64 distribution. Select `antismash` after the TAFFISH launcher for the local command-line program.

- The required databases are already in `/local/databases`. The separate `download-antismash-databases` utility uses the network.
- Bundled helpers include `prodigal` for gene prediction and `diamond`, `hmmscan`, `hmmsearch`, `blastp` and `makeblastdb` for searches and database preparation.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install antismash 8.0.4-r2
```

## Quick Start

Check the full antiSMASH option list, including advanced options.

```sh
taf-antismash-v8.0.4-r2 antismash --help-showall
```

Read the native usage text in the terminal. The launcher has a separate help page.

## Usage

### Basic Usage

Show TAFFISH wrapper help and version:

```sh
taf-antismash --help
taf-antismash --version
taf-antismash --compile
```

Show upstream antiSMASH help and version:

```sh
taf-antismash antismash --help
taf-antismash antismash --help-showall
taf-antismash antismash --version
```

Run a default analysis:

```sh
taf-antismash \
  --taxon bacteria \
  --output-dir antismash-out \
  genome.gbk
```

Run a minimal analysis:

```sh
taf-antismash \
  --taxon bacteria \
  --minimal \
  --output-dir antismash-minimal \
  genome.gbk
```

Run a minimal bacterial FASTA analysis with Prodigal gene finding:

```sh
taf-antismash \
  --taxon bacteria \
  --genefinding-tool prodigal \
  --minimal \
  --output-dir antismash-fasta-minimal \
  genome.fa
```

Run with selected extra analyses:

```sh
taf-antismash \
  --taxon bacteria \
  --cb-general \
  --cb-knownclusters \
  --pfam2go \
  --output-dir antismash-clusterblast \
  genome.gbk
```

Regenerate outputs from a previous antiSMASH JSON file:

```sh
taf-antismash \
  --reuse-results previous-run.json \
  --output-dir regenerated-output
```

### Command Mode

`taf-antismash --help` prints this TAFFISH app help. Normal antiSMASH
option-led calls can be passed directly to the default upstream command:

```sh
taf-antismash --minimal --output-dir out genome.gbk
```

Because `command_mode = true`, a first non-option argument is treated as an
executable inside the same container. This exposes helper programs and
dependencies without adding extra wrappers:

```sh
taf-antismash antismash --version
taf-antismash download-antismash-databases --help
taf-antismash diamond version
taf-antismash hmmscan -h
taf-antismash blastp -version
taf-antismash python3 -c 'import antismash; print(antismash.__version__)'
```

Use command mode for upstream `--help` and `--version`, because those names are
also TAFFISH wrapper options:

```sh
taf-antismash antismash --help
taf-antismash antismash --version
```

The official upstream Docker wrapper uses an `input output options...` calling
style to manage Docker mounts. TAFFISH instead exposes the normal upstream
`antismash` command line directly, so use antiSMASH options such as
`--output-dir` yourself.

### TAFFISH help

```sh
taf-antismash-v8.0.4-r2 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/antismash/8.0.4-r2/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

antiSMASH accepts annotated GenBank inputs and FASTA inputs. GenBank is usually
preferred when curated features are available; FASTA input can be used with
antiSMASH gene-finding options such as `--genefinding-tool prodigal`. Set
`--taxon bacteria` or `--taxon fungi` explicitly for reproducible local and flow
usage.

Typical outputs include:

- JSON results for result reuse and downstream parsing
- HTML reports and static assets when HTML output is enabled
- GenBank/EMBL-style annotated sequence outputs
- module-specific result files depending on enabled analyses

Use `--output-dir DIR` to keep outputs explicit. The wrapper does not create a
TAFFISH-specific output layout.

## Technical Details

Release: [v8.0.4-r2](https://github.com/taffish/antismash/tree/v8.0.4-r2) · [Package manifest](https://github.com/taffish/antismash/blob/e38892ebf748a9196f45415c012e70c772e4c5a2/taffish.toml) · Image: `ghcr.io/taffish/antismash:8.0.4-r2`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [antiSMASH](https://antismash.secondarymetabolites.org/),
the antibiotics and Secondary Metabolite Analysis SHell for bacterial and
fungal secondary metabolite biosynthetic gene cluster prediction.

This app packages antiSMASH `8.0.4-r2` using the official
`antismash/standalone:8.0.4` Docker image as the base image. That upstream
standalone image includes the required antiSMASH databases, so normal local
runs do not need a separate database download. The tradeoff is size: upstream
documents the standalone image as roughly a 9 GB download.

</details>

<details>
<summary>Package Identity</summary>

- name: `antismash`
- command: `taf-antismash`
- version: `8.0.4-r2`
- kind: `tool`
- image: `ghcr.io/taffish/antismash:8.0.4-r2`
- upstream: antiSMASH tag `8-0-4`
- runtime version: antiSMASH `8.0.4`
- upstream Docker base: `antismash/standalone:8.0.4`
- upstream Docker digest: `sha256:d3f390e687cfe02f1387be40256dddbf678e91bc56b96c36da07b56ec8bda29d`
- default command: `antismash`
- native platform: `linux/amd64`

</details>

<details>
<summary>Installation notes and alternatives</summary>

```sh
taf install antismash
```

Install the exact release:

```sh
taf install antismash 8.0.4-r2
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Runtime Contents</summary>

The image keeps the official antiSMASH standalone runtime intact and only
overrides the Docker entrypoint so TAFFISH can expose the upstream CLI directly.

Bundled software and resources include:

- antiSMASH `8.0.4`
- the standalone antiSMASH database set under `/local/databases`
- Python 3 and antiSMASH Python modules
- DIAMOND
- HMMER 2/3 tooling used by antiSMASH modules
- Prodigal
- NCBI BLAST+
- FastTree and other helper programs shipped by the official image
- MEME suite components present in the official image

The official antiSMASH documentation describes the standalone image as the
zero-fuss Docker route with required databases included. A lighter upstream
`standalone-lite` route exists, but this TAFFISH app intentionally packages the
full standalone image so core analyses are not blocked by missing databases.
The upstream image declares `/databases` as a Docker volume for wrapper/user
overrides, but the full standalone image's default antiSMASH configuration uses
the built-in database directory at `/local/databases`.

</details>

<details>
<summary>Platform</summary>

The official standalone image is published as `linux/amd64`. This app declares
native support for `linux/amd64` only and asks Docker/Podman to run with
`--platform linux/amd64` from `src/main.taf`. On Apple Silicon or other arm64
hosts, Docker/Podman may run it through amd64 emulation; that is not native
arm64 support. Apptainer behavior depends on site configuration and whether the
host can run amd64 containers.

</details>

<details>
<summary>Boundaries</summary>

This app is a tool wrapper, not a TAFFISH flow. It does not choose taxon,
genome-quality thresholds, clusterblast options, fungal versus bacterial
interpretation, or downstream biological filtering for the user.

This app does not bundle:

- input genomes or example datasets
- MIBiG downloads beyond what the official standalone database set includes
- remote antiSMASH web-service submission
- custom private databases, unless users mount them and pass `--databases PATH`
- workflow-level batching, QC, comparative genomics, or report aggregation

Runtime network access is not required for normal standalone runs. Commands
that explicitly download or update databases, or workflows that fetch input
genomes, require network access and should use a persistent host-mounted
directory.

</details>

<details>
<summary>Smoke Coverage</summary>

Smoke tests cover:

- wrapper metadata and TAFFISH build parsing
- antiSMASH Python package version and upstream CLI version
- upstream help and full-help option surface
- bundled `/local/databases` presence and antiSMASH module-data preparation
- key helper executables: DIAMOND, HMMER, Prodigal, and BLAST+
- a tiny offline FASTA run with `--taxon bacteria --genefinding-tool prodigal
  --minimal`, checking that a JSON result file is produced

The smoke run is intentionally small. It does not validate biological accuracy,
large genomes, every optional module, or performance on production datasets.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: AGPL-3.0-or-later; bundled databases, third-party tools, and data resources retain their own upstream terms.

### License Boundary

The TAFFISH app packaging files are licensed under Apache-2.0. The packaged
upstream antiSMASH software is licensed under AGPL-3.0-or-later. Bundled
databases, third-party command-line tools, models, and data resources keep
their own upstream license terms and notices.

### Citation

For antiSMASH 8, cite:

Blin et al. 2025. antiSMASH 8.0: extended gene cluster detection capabilities
and analyses of chemistry, enzymology, and regulation. Nucleic Acids Research.
DOI: `10.1093/nar/gkaf334`; PMID: `40276974`.

Useful official documentation:

- <https://docs.antismash.secondarymetabolites.org/install/>
- <https://docs.antismash.secondarymetabolites.org/command_line/>
- <https://github.com/antismash/antismash/tree/8-0-4>

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.

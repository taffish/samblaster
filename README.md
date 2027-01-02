# samblaster

samblaster marks duplicates in paired-end SAM records grouped by read name and extracts discordant pairs and split reads.

samblaster is developed by the [samblaster project](https://github.com/GregoryFaust/samblaster). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `samblaster` · `0.1.26-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/samblaster/0.1.26-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/samblaster) and [GHCR](https://github.com/taffish/samblaster/pkgs/container/samblaster).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**SAMBLASTER 0.1.26** provides `samblaster` for marking duplicates and extracting discordant pairs and split reads. It accepts SAM text grouped by read ID. BAM and CRAM inputs require separate conversion.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install samblaster 0.1.26-r1
```

## Quick Start

Supply a read-name-grouped `input.sam`. Choose a new output filename.

```sh
taf-samblaster-v0.1.26-r1 samblaster -i input.sam -o marked.sam
```

Inspect the flags in `marked.sam`; marking differs from removal.

## Usage

### Additional examples

Show the TAFFISH package version:

```sh
taf-samblaster --version
```

Show the upstream samblaster version:

```sh
taf-samblaster -- --version
taf-samblaster samblaster --version
```

Mark duplicates in a read-id grouped SAM file:

```sh
taf-samblaster samblaster -i input.sam -o marked.sam
```

Stream SAM through samblaster:

```sh
cat input.sam | taf-samblaster samblaster -o marked.sam
```

Write duplicate-marked SAM to stdout:

```sh
taf-samblaster samblaster -i input.sam > marked.sam
```

Extract discordant pairs, split reads, and unmapped/clipped reads while marking
duplicates:

```sh
taf-samblaster samblaster \
  -i input.sam \
  -o marked.sam \
  -d discordant.sam \
  -s splitters.sam \
  -u unmapped.fq
```

### Common Pipelines

This image intentionally packages samblaster only. It does not include `bwa`,
`samtools`, genome indexes, or downstream SV callers. Use separate TAFFISH apps
or host tools for those pipeline stages.

Example with external tools:

```sh
bwa mem ref.fa r1.fq r2.fq \
  | taf-samblaster samblaster \
  | samtools view -Sb - > sample.bam
```

When upstream `bwa mem -M` is used, also pass `-M` to samblaster:

```sh
bwa mem -M ref.fa r1.fq r2.fq \
  | taf-samblaster samblaster -M \
  | samtools view -Sb - > sample.bam
```

To extract evidence from a BAM that already has duplicate marks:

```sh
samtools view -h sample.bam \
  | taf-samblaster samblaster -a -e -d sample.disc.sam -s sample.split.sam -o /dev/null
```

### Key Options

```text
-i, --input FILE            read SAM from FILE instead of stdin
-o, --output FILE           write SAM to FILE instead of stdout
-d, --discordantFile FILE   write discordant read pairs to SAM
-s, --splitterFile FILE     write split-read alignments to SAM
-u, --unmappedFile FILE     write unmapped/clipped reads as FASTQ or FASTA
-a, --acceptDupMarks        use duplicate flags already present in input
-e, --excludeDups           omit duplicates from evidence outputs
-r, --removeDups            remove duplicates from all outputs
--addMateTags               add MC and MQ tags to paired-end SAM records
--ignoreUnmated             allow singleton/unmated input when appropriate
-M                          compatibility mode for older bwa mem -M output
-h, --help                  print upstream help to stderr
-q, --quiet                 reduce upstream statistics
--version                   print upstream version to stderr
```

### Wrapper Notes

The TAFFISH wrapper reserves `-h`, `--help`, `-v`, `--version`, `--compile`, and
`--` for wrapper-level behavior. For upstream option-leading calls, use `--` or
explicit command mode:

```sh
taf-samblaster -- --help
taf-samblaster -- --version
taf-samblaster samblaster --help
```

For ordinary analysis commands, explicit command mode is the clearest form:

```sh
taf-samblaster samblaster -i input.sam -o output.sam
```

With `command_mode=true`, `taf-samblaster samblaster ...` runs the executable
inside the container. The default body also invokes `samblaster` directly, so
`taf-samblaster -- -i input.sam -o output.sam` is equivalent.

### TAFFISH help

```sh
taf-samblaster-v0.1.26-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/samblaster/0.1.26-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Input Contract

samblaster works on SAM text, not BAM or CRAM directly. The input SAM must:

```text
contain sequence header records
be read-id grouped, so all alignments for a QNAME are adjacent
use ordinary SAM FLAG, CIGAR, SEQ, and QUAL fields
```

Aligners such as `bwa mem` naturally produce read-id grouped SAM. Existing BAM
or coordinate-sorted files should be converted or query-name grouped outside
this app before they are passed to samblaster.

### Outputs

By default, samblaster writes all input alignments to SAM output in the same
order, marking duplicate alignments with SAM FLAG `0x400`. The `--removeDups`
option removes duplicates instead.

Optional evidence outputs:

```text
discordant SAM      from -d/--discordantFile
split-read SAM      from -s/--splitterFile
unmapped FASTQ/FASTA from -u/--unmappedFile
```

The unmapped/clipped file is FASTQ when QUAL values are available, otherwise
FASTA. Clipped-read output requires soft clipping in the input SAM.

## Technical Details

Release: [v0.1.26-r1](https://github.com/taffish/samblaster/tree/v0.1.26-r1) · [Package manifest](https://github.com/taffish/samblaster/blob/fa755b58057d9221df816d9f4a5fc1ef8f9d9476/taffish.toml) · Image: `ghcr.io/taffish/samblaster:0.1.26-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [samblaster](https://github.com/GregoryFaust/samblaster),
the fast C++ tool for marking duplicates in read-id grouped paired-end SAM
streams and extracting structural-variant evidence reads.

This app packages upstream `samblaster v.0.1.26` as `samblaster 0.1.26-r1`.
The default TAFFISH command runs the upstream `samblaster` executable directly,
and command mode remains enabled so the same image can also be inspected with
`taf-samblaster samblaster ...`.

Package metadata:

```text
name: samblaster
command: taf-samblaster
version: 0.1.26-r1
kind: tool
image: ghcr.io/taffish/samblaster:0.1.26-r1
upstream release: v.0.1.26
upstream runtime banner: samblaster: Version 0.1.26
```

</details>

<details>
<summary>Container Contents</summary>

The image contains:

```text
samblaster
Debian glibc and libstdc++ runtime
upstream README, supplemental PDF, and MIT license text under /opt/samblaster
```

samblaster is a self-contained executable. Source inspection found no runtime
calls to `bwa`, `samtools`, shells, compressors, databases, or plotting tools.
Those tools are part of user pipelines, not hidden dependencies of this app.

</details>

<details>
<summary>Build Notes</summary>

The Dockerfile builds from the upstream release tarball:

```text
https://github.com/GregoryFaust/samblaster/releases/download/v.0.1.26/samblaster-v.0.1.26.tar.gz
sha256: 6b42a53d64a3ed340852028546693a24c860f236fd70e90c2b24fde9dcc4fd63
tag commit: b642639117eafedc760d8b84c0d2c4872b0da084
```

The binary is compiled from source inside the image and supports both declared
platforms:

```text
linux/amd64
linux/arm64
```

</details>

<details>
<summary>Smoke Coverage</summary>

The package smoke checks are self-contained and offline. They verify:

```text
samblaster command existence
runtime version banner: samblaster: Version 0.1.26
upstream help text
libstdc++ linkage through ldd
duplicate marking on a tiny paired-end SAM
duplicate removal with --removeDups
discordant-pair extraction with -d
split-read extraction with -s
unmapped/clipped FASTQ extraction with -u
```

Smoke tests validate the container, command surface, and small functional paths.
They do not replace full biological validation on production alignment data.

</details>

<details>
<summary>Maintainer Commands</summary>

```sh
taf check
taf build
docker build -t ghcr.io/taffish/samblaster:0.1.26-r1 -f docker/Dockerfile .
taf publish --release --dry-run
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Upstream

- Project: samblaster
- Source: <https://github.com/GregoryFaust/samblaster>
- Packaged release: <https://github.com/GregoryFaust/samblaster/releases/tag/v.0.1.26>
- Upstream license: MIT
- Citation: Faust and Hall 2014, *Bioinformatics*
- DOI: <https://doi.org/10.1093/bioinformatics/btu314>
- PMID: <https://pubmed.ncbi.nlm.nih.gov/24812344/>

### License

The TAFFISH packaging files are licensed under Apache-2.0. Upstream samblaster
is distributed under the MIT License.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.

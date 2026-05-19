samblaster 0.1.26-r1

TAFFISH wrapper for upstream samblaster v.0.1.26.

Usage:
  taf-samblaster --version
  taf-samblaster -- --version
  taf-samblaster -- --help
  taf-samblaster samblaster [samblaster options]
  taf-samblaster -- [samblaster options]
  taf-samblaster --compile [args...]

Wrapper options:
  -h, --help       Show this TAFFISH help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Pass following arguments to the .taf program

Upstream:
  samblaster marks duplicates in read-id grouped paired-end SAM streams.
  It can also write discordant read pairs, split-read alignments, and
  unmapped/clipped reads to side files.

Common examples:
  taf-samblaster -- --version
  taf-samblaster samblaster --help
  taf-samblaster samblaster -i input.sam -o marked.sam
  taf-samblaster samblaster -i input.sam -o marked.sam -d discordant.sam -s splitters.sam
  cat input.sam | taf-samblaster samblaster -o marked.sam

Important input contract:
  samblaster reads SAM text, not BAM or CRAM directly.
  Input SAM must contain sequence header records.
  Input alignments must be read-id grouped, so records with the same QNAME
  are adjacent.

Selected upstream options:
  -i, --input FILE            read SAM from FILE instead of stdin
  -o, --output FILE           write SAM to FILE instead of stdout
  -d, --discordantFile FILE   write discordant read pairs to SAM
  -s, --splitterFile FILE     write split-read alignments to SAM
  -u, --unmappedFile FILE     write unmapped/clipped reads as FASTQ or FASTA
  -a, --acceptDupMarks        accept duplicate flags already in input
  -e, --excludeDups           omit duplicates from evidence side outputs
  -r, --removeDups            remove duplicates from all output files
      --addMateTags           add MC and MQ tags to paired-end SAM records
      --ignoreUnmated         allow singleton/unmated input when appropriate
  -M                          compatibility mode for older bwa mem -M output
  -h, --help                  print upstream help to stderr
  -q, --quiet                 reduce upstream statistics
      --version               print upstream version to stderr

Wrapper notes:
  Use explicit command mode for normal analysis:
    taf-samblaster samblaster -i input.sam -o output.sam

  Use -- or command mode for upstream option-leading calls:
    taf-samblaster -- --help
    taf-samblaster samblaster --version

Container contents:
  samblaster
  Debian glibc and libstdc++ runtime
  upstream README, supplemental PDF, and MIT license under /opt/samblaster

Boundary:
  This image does not include bwa, samtools, indexes, or downstream SV callers.
  Convert BAM/CRAM to read-id grouped SAM outside this app before use.

Smoke coverage:
  version/help/linkage checks
  duplicate marking and duplicate removal
  discordant, split-read, and unmapped/clipped side-output paths

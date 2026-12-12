# Dataset and methods

[Overview](README.md) · [Evidence sources](PROVENANCE_CHECKPOINT.md)

## Local assembly measurements

The [summary](data/assemblies.tsv) covers three files named `<run>.unicycler.assembly.fasta`. Each FASTA record counts as one contig with no length filter. Total length includes all sequence characters excluding whitespace. GC percentage uses total length as the denominator. N50 is the length of the contig that brings cumulative length to at least half the total when ordered from longest to shortest. SHA-256 covers the original file bytes, including headers and line endings.

All three drafts contain zero N bases. Breaks between contigs remain unresolved. These measurements alone cannot establish completeness, purity or taxonomic identity.

## Historical software

| Software | General purpose | Historical evidence |
| --- | --- | --- |
| SRA Toolkit | Retrieve archived sequence reads | Command record |
| Trim Galore | Read trimming and quality preparation | Command record |
| Unicycler | Genome assembly | Historical wrapper invocation |
| gzip | File compression | Command record |

References: [SRA archive, Leinonen et al. (2011)](https://doi.org/10.1093/nar/gkq1019); [Trim Galore project](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/); [Unicycler, Wick et al. (2017)](https://doi.org/10.1371/journal.pcbi.1005595). These identify the software or data resource, not installed versions. The historical wrapper is not tracked, and no commands have been rerun.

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

## XB42 assembly and annotation history

NCBI lists Illumina NovaSeq for both revisions. The [assembly records](data/assembly_history.tsv) list SPAdes 3.15.1 for v1 and Unicycler 0.5.1 with SPAdes 4.0.0 for v2. These software versions apply to XB42 only.

The [annotation records](data/annotation_history.tsv) come from the NCBI Datasets panels for [v1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_030345875.1/) and [v2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_030345875.2/). Dates below refer to annotation by the NCBI Prokaryotic Genome Annotation Pipeline (PGAP). Assembly release dates appear in the [revision history](PROVENANCE_CHECKPOINT.md#xb42-assembly-history).

| Assembly accession | Archive | Annotation date | PGAP | Genes | Protein-coding |
| --- | --- | --- | --- | ---: | ---: |
| GCA_030345875.1 | GenBank | 2023-06-21 | 6.5 | 4376 | 4084 |
| GCF_030345875.1 | RefSeq | 2024-05-12 | 6.7 | 4378 | 4067 |
| GCA_030345875.2 | GenBank | 2024-09-23 | 6.8 | 4362 | 4114 |
| GCF_030345875.2 | RefSeq | 2026-02-17 | 6.10 | 4361 | 4088 |

From v1 to v2, the protein-coding count increased by 30 in GenBank and 21 in RefSeq. Each annotation used a different PGAP release, so these counts alone cannot establish the effect of changing assembly methods. Cite the archive, assembly accession and annotation date when reporting gene counts.

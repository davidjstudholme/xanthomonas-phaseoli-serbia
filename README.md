# Serbian bean isolates of *Xanthomonas* | *X. phaseoli* project

**[BioProject PRJNA985259](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA985259)** · [SRA reads](https://www.ncbi.nlm.nih.gov/sra/?term=PRJNA985259) · [NCBI assemblies](https://www.ncbi.nlm.nih.gov/datasets/genome/?bioproject=PRJNA985259)

The original collection list records **XB42, XB52, XB61 and XB71** from bean at Rimski Šančevi, Serbia, in 2016. It uses the name *Xanthomonas axonopodis* pv. *phaseoli*. Later project notes describe three bean isolates as *X. phaseoli* pv. *phaseoli*. The [nomenclature review](LITERATURE_CONTEXT.md) explains why the historical label alone cannot resolve their identities.

## BioSamples and released genomes

The GenBank release notice pairs each BioSample with a whole-genome shotgun (WGS) master. Cite **PRJNA985259** for the reads. [Download the accession table](data/genbank.tsv).

| Strain | WHRI | BioSample | WGS master | GenBank | RefSeq |
| --- | --- | --- | --- | --- | --- |
| XB71 | 10165 | [SAMN35794976](https://www.ncbi.nlm.nih.gov/biosample/SAMN35794976) | [JAUALJ000000000](https://www.ncbi.nlm.nih.gov/nuccore/JAUALJ000000000) | [GCA_030345935.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_030345935.2/) | [GCF_030345935.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_030345935.2/) |
| XB42 | 10162 | [SAMN35794977](https://www.ncbi.nlm.nih.gov/biosample/SAMN35794977) | [JAUALI000000000](https://www.ncbi.nlm.nih.gov/nuccore/JAUALI000000000) | [GCA_030345875.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_030345875.2/) | [GCF_030345875.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_030345875.2/) |
| XB52 | 10163 | [SAMN35794978](https://www.ncbi.nlm.nih.gov/biosample/SAMN35794978) | [JAUALH000000000](https://www.ncbi.nlm.nih.gov/nuccore/JAUALH000000000) | [GCA_030345865.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_030345865.2/) | [GCF_030345865.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_030345865.2/) |

**WHRI 10164 has conflicting labels.** The BioSample and SRA titles say XB52, while the BioSample `isolate` field says XB61. WHRI 10163 consistently identifies XB52. The [four BioSample records](data/biosamples.tsv) preserve both fields pending confirmation from the original sample sheet.

[XB42 revision history](PROVENANCE_CHECKPOINT.md#xb42-assembly-history) records contig-level assemblies on 26 June 2023 (v1) and 28 September 2024 (v2). The [XB42 methods and annotation table](DATASET.md#xb42-assembly-and-annotation-history) documents the change from SPAdes 3.15.1 to Unicycler 0.5.1 with SPAdes 4.0.0.

## Historical runs and local Unicycler drafts

The [commands](01_unicycler_assemblies/commands.sh) list four runs. Three local FASTA filenames identify runs. **The two tables cannot yet be joined by row order.**

**Why only three drafts?** The [SRA experiment](https://www.ncbi.nlm.nih.gov/sra/SRX20716785) for WHRI 10164 ([SAMN35794979](https://www.ncbi.nlm.nih.gov/biosample/SAMN35794979)) reports **one paired-end spot totalling 302 bases**. SRR24958746 has insufficient data for genome assembly. Its BioSample is absent from the three releases above. The [run inventory](data/runs.tsv) leaves the other three strain assignments open.

| SRA run | Contigs | Total bp | N50 (bp) | Longest (bp) | GC (%) |
| --- | ---: | ---: | ---: | ---: | ---: |
| [SRR24958746](https://www.ncbi.nlm.nih.gov/sra/SRR24958746) | Insufficient data | — | — | — | — |
| [SRR24958747](https://www.ncbi.nlm.nih.gov/sra/SRR24958747) | 194 | 5,022,639 | 95,934 | 224,725 | 64.942 |
| [SRR24958748](https://www.ncbi.nlm.nih.gov/sra/SRR24958748) | 183 | 5,038,105 | 100,050 | 245,959 | 64.945 |
| [SRR24958749](https://www.ncbi.nlm.nih.gov/sra/SRR24958749) | 195 | 4,969,024 | 95,737 | 224,585 | 64.975 |

[Assembly statistics and SHA-256 checksums](data/assemblies.tsv) describe the local files. GenBank processing may change sequence records. See [methods](DATASET.md), [evidence and limitations](PROVENANCE_CHECKPOINT.md), [research roadmap](RESEARCH_ROADMAP.md) and [handover](RESEARCH_HANDOVER.md).

## Workflow

1. Retrieve paired reads with fasterq-dump and compress FASTQ files.
2. Trim paired reads using Trim Galore (quality threshold 30).
3. Assemble with Unicycler via the historical unicycler-runner.py wrapper.
4. Create symbolic links to assembly.fasta outputs.

The wrapper and raw reads are not tracked; review software versions and supply the wrapper or equivalent reviewed Unicycler commands before rerunning. The commands document the original workflow, not a fully self-contained pipeline. Assembly quality and completeness are not established by this page.

## Related research resources

Published companion studies include the [Serbian *X. campestris* genome resource](https://doi.org/10.1099/acmi.0.000870.v3) (2024) and [Serbian *X. euvesicatoria* genome resource](https://doi.org/10.1099/acmi.0.001138.v4) (2026). These are distinct collections, not evidence of individual strain assignments here.


See the [central bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes) for assembly provenance, public accession reconciliation and selection evidence, and its [companion repository index](https://github.com/davidjstudholme/assembling-bacterial-genomes/blob/main/RELATED_REPOSITORIES.md). Shared strains or projects do not establish sequence identity between assembly versions.

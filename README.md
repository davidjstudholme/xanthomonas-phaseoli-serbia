# Genome resources for Serbian *Xanthomonas phaseoli* isolates

This repository documents short-read assembly commands for 4 paired-end sequencing runs associated with Serbian *Xanthomonas phaseoli*.

## Project at a glance

Four historical paired-end read datasets are recorded. The tracked archive contains assembly commands but no assembly quality reports or comparative results. Species and pathovar identity, host, collection history and versioned public assembly associations remain to be reconciled.

- [Dataset and software provenance](DATASET.md)
- [Current provenance checkpoint and outstanding evidence](PROVENANCE_CHECKPOINT.md)
- [Literature, taxonomy and publication context](LITERATURE_CONTEXT.md)
- [Research roadmap and manuscript plan](RESEARCH_ROADMAP.md)
- [Research handover](RESEARCH_HANDOVER.md)

## Raw sequencing data

| SRA run |
|---|
| [SRR24958746](https://www.ncbi.nlm.nih.gov/sra/SRR24958746) |
| [SRR24958747](https://www.ncbi.nlm.nih.gov/sra/SRR24958747) |
| [SRR24958748](https://www.ncbi.nlm.nih.gov/sra/SRR24958748) |
| [SRR24958749](https://www.ncbi.nlm.nih.gov/sra/SRR24958749) |

Run accessions are transcribed from the [recorded commands](01_unicycler_assemblies/commands.sh). Strain, BioSample, BioProject and assembly accession associations are not yet independently reconciled here.

## Workflow

1. Retrieve paired reads with fasterq-dump and compress FASTQ files.
2. Trim paired reads using Trim Galore (quality threshold 30).
3. Assemble with Unicycler via the historical unicycler-runner.py wrapper.
4. Create symbolic links to assembly.fasta outputs.

The wrapper and raw reads are not tracked; review software versions and supply the wrapper or equivalent reviewed Unicycler commands before rerunning. The commands document the original workflow, not a fully self-contained pipeline. Assembly quality and completeness are not established by this page.

## Related research resources

Published companion studies include the [Serbian *X. campestris* genome resource](https://doi.org/10.1099/acmi.0.000870.v3) (2024) and [Serbian *X. euvesicatoria* genome resource](https://doi.org/10.1099/acmi.0.001138.v4) (2026). These are distinct collections, not evidence of the identity or host of the four records here.


See the [central bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes) for assembly provenance, public accession reconciliation and selection evidence, and its [companion repository index](https://github.com/davidjstudholme/assembling-bacterial-genomes/blob/main/RELATED_REPOSITORIES.md). Shared strains or projects do not establish sequence identity between assembly versions.

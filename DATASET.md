# Dataset and historical software provenance

[Overview](README.md)

Complete tracked tree reviewed at efe32ef4538492cc01b0cd7044232598abea541c on 12 December 2026. Four distinct SRA accessions are recorded in the historical assembly commands: SRR24958746, SRR24958747, SRR24958748 and SRR24958749. The command file records paired-end read acquisition, trimming and short-read assembly. No genome sequences, run-to-strain mapping, assembly reports or environment inventories are tracked. The central genome catalogue was searched for phaseoli references; no matching study cohort was established. A separate *X. cannabis* pv. *phaseoli* entry is not assumed to be related.

| Software | General purpose | Historical evidence |
| --- | --- | --- |
| SRA Toolkit | Retrieve archived sequence reads | Command record |
| Trim Galore | Read trimming and quality preparation | Command record |
| Unicycler | Genome assembly | Historical wrapper invocation |
| gzip | File compression | Command record |

References: [SRA archive, Leinonen et al. (2011)](https://doi.org/10.1093/nar/gkq1019); [Trim Galore project](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/); [Unicycler, Wick et al. (2017)](https://doi.org/10.1371/journal.pcbi.1005595). These identify the software or data resource, not installed versions. The historical wrapper is not tracked, and no commands have been rerun.

## Scientific context

Published Serbian research on common bacterial blight of bean includes historical nomenclature, as recorded in the [EPPO distribution entry](https://gd.eppo.int/taxon/XANTPH/distribution/RS). This provides regional context, not evidence that the four study isolates came from bean or belong to pv. *phaseoli*. Maintain historical labels separately from any reviewed taxonomic interpretation. The public assembly associations and current records could not be independently established in this review.

See [literature context](LITERATURE_CONTEXT.md) for a peer-reviewed review of common bacterial blight nomenclature and confirmed companion publication citations. No study-specific taxonomic assignment follows from these references.

A subsequent [provenance checkpoint](PROVENANCE_CHECKPOINT.md) records the attempted NCBI/ENA lookup and confirms that study-specific metadata remain unresolved.

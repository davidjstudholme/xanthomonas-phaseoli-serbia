# Research handover

Start with the [evidence table](PROVENANCE_CHECKPOINT.md). The most useful missing record is a run table containing Run, BioSample and the original sample alias for [PRJNA985259](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=PRJNA985259).

The [assembly table](data/genbank.tsv) now links XB42, XB52 and XB71 to versioned GenBank and RefSeq records. Join the missing run metadata to [GenBank](data/genbank.tsv) by exact BioSample and to [local files](data/assemblies.tsv) by exact run. Retain unmatched rows and flag duplicate keys. Check aliases against the original collection inventory. Record the source and retrieval date for each assignment.

SRR24958746 maps to WHRI 10164. Check the original submission sheet for the XB52/XB61 discrepancy before assigning an isolate or requesting an archive correction. Focus reconciliation on SRR24958747, SRR24958748 and SRR24958749. Keep private correspondence and original FASTAs outside Git. See the [roadmap](RESEARCH_ROADMAP.md) for publication priorities.

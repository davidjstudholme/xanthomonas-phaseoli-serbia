# Research handover

Start with the [evidence table](PROVENANCE_CHECKPOINT.md). The most useful missing record is a run table containing Run, BioSample and the original sample alias for [PRJNA985259](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=PRJNA985259).

Join to [GenBank](data/genbank.tsv) by exact BioSample and to [local files](data/assemblies.tsv) by exact run. Retain unmatched rows and flag duplicate keys. Check aliases against the original collection inventory. Record the source and retrieval date for each assignment.

Check the disposition of SRR24958746 separately. Keep private correspondence and original FASTAs outside Git. See the [roadmap](RESEARCH_ROADMAP.md) for publication priorities.

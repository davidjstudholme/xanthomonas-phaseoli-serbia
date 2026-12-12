# Research handover

Start with the [evidence table](PROVENANCE_CHECKPOINT.md). The most useful missing record is a run table containing Run, BioSample and the original sample alias for [PRJNA985259](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=PRJNA985259).

The [assembly table](data/genbank.tsv) now links XB42, XB52 and XB71 to versioned GenBank and RefSeq records. Join the missing run metadata to [GenBank](data/genbank.tsv) by exact BioSample and to [local files](data/assemblies.tsv) by exact run. Retain unmatched rows and flag duplicate keys. Check aliases against the original collection inventory. Record the source and retrieval date for each assignment.

SRR24958746 maps to WHRI 10164. Check the original submission sheet for the XB52/XB61 discrepancy before assigning an isolate or requesting an archive correction. Focus reconciliation on SRR24958747, SRR24958748 and SRR24958749. Keep private correspondence and original FASTAs outside Git. See the [roadmap](RESEARCH_ROADMAP.md) for publication priorities.

## Next Linux session

From the repository root, check the working tree and identify available command-line tools before choosing commands for the installed versions.

```bash
git status -sb
git log -1 --oneline
for tool in datasets dataformat esearch efetch curl jq; do
    command -v "$tool" || printf '%s unavailable in this environment\n' "$tool"
done
```

1. **Resolve run identities first.** Request SRA RunInfo for PRJNA985259 with EDirect. Inspect the header and compare the returned run set with [runs.tsv](data/runs.tsv). Check SRR24958746 against SAMN35794979 as a known pair. If EDirect reports an SSL error or returns incomplete output, try the SRA Run Selector metadata export. Never infer links from accession order.
2. **Check assembly history.** Use NCBI Datasets metadata reports for the accession pairs in [genbank.tsv](data/genbank.tsv). Check previous revisions for XB52 and XB71 against NCBI revision histories. Record assembly names, release dates, levels, methods and versions in [assembly_history.tsv](data/assembly_history.tsv). XB42 is the documented example. Verify each strain separately.
3. **Keep annotations dated.** Compare archive, accession version, annotation date, PGAP version and gene counts with [annotation_history.tsv](data/annotation_history.tsv). Preserve earlier snapshots if RefSeq has changed. Leave unavailable historical fields explicitly unresolved.
4. **Review before committing.** Record retrieval date, tool versions and successful metadata queries in the provenance notes. Check unique keys and unmatched rows, then review the staged diff. Keep temporary exports outside Git. Matching metadata alone cannot establish sequence identity between local files and deposits.

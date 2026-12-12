# Evidence as of 12 December 2026

| Source | What it establishes | Open question |
| --- | --- | --- |
| Original collection inventory | XB42, XB52, XB61 and XB71 from bean, Rimski Šančevi, Serbia, 2016, labelled *X. axonopodis* pv. *phaseoli* | Which runs correspond to XB42, XB52 and XB71? |
| Later project summary | Three bean isolates described as *X. phaseoli* pv. *phaseoli* | Which three, and on what identification evidence? |
| SRA processing notice | PRJNA985259 is the citation accession. Scheduled release was 20 June 2023. | Which BioSamples accompany the three drafts? |
| [Command file](01_unicycler_assemblies/commands.sh) and [local file inventory](data/assemblies.tsv) | Four runs listed, three run-labelled FASTAs examined | The commands alone cannot establish assembly success. |
| [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra/SRX20716785), supplied screenshot | SRR24958746 links to WHRI 10164, SAMN35794979, labelled *X. phaseoli* pv. *phaseoli*. The paired Illumina NovaSeq 6000 run contains one spot (302 bases). | The cause of the low yield is unknown. |
| [BioProject BioSample summary](data/biosamples.tsv), supplied screenshot | Titles and strain fields agree for XB71, XB42 and XB52. For WHRI 10164 the title says XB52 and the isolate field says XB61. | Which label does the primary sample sheet support? |
| GenBank release confirmation | [Three distinct BioSample–WGS pairs](data/genbank.tsv) for Serbian *X. phaseoli* Unicycler assemblies | The release notice gives WGS masters only. |
| [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/genome/?bioproject=PRJNA985259), supplied screenshot | Three version 2 GenBank and RefSeq pairs matched by strain modifier to concordant BioSample records. All three taxonomy checks show OK. | Do the local drafts match the deposited versions? |

The repeated GenBank notices refer to one submission. The accession assignment and release messages agree. Live archive lookups did not independently resolve the remaining links. Equal counts alone cannot establish that the local drafts correspond to the three releases. The [run inventory](data/runs.tsv) retains SRR24958746 for provenance. Its archived data are insufficient for assembly. SRA lists 19 June 2023 as the run publication date, distinct from the scheduled release date above.

The BioSample table joins the screenshot to the release notice by exact BioSample accession. Blank WGS means no match in this release. SRS identifiers refer to samples. They cannot establish SRR run assignments by numerical order. The blank isolate for SRR24958746 reflects the label conflict.

The taxonomy check status is transcribed from NCBI. It does not independently establish pathovar identity. The conflicting title for WHRI 10164 was excluded from the strain match.

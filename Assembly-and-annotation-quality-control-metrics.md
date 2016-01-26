The following QC metrics are being implemented in the IRIDA assembly/annotation pipeline.  Separate tables have been included for each RC tool instance in the workflow:

*Terminology issue: size vs. length?  Size is multi-dimensional; length is distance, more precise.*

|Name | Issue | Implication | Metric |
| --- | --- | --- | --- |
| **Sample assembly size** | Too small / large (compared to species average) | Wrong reference genome / Poor depth of coverage? | Sum up all contig lengths (before or after filtering for repeats) and compare to appropriate reference genome.  E.g. salmonella: 4.5m nucleotides +/- 3% missing coverage.  Where reference genome is not very similar: relaxed range 6% to 10%.  E.g. e-coli sub-species.  Genome taxonomic id should be mapped to tolerance percentage.
Pipeline design
Find closest genome, then assess genome size.
Source: built-in list

Input:
Species specific:
reference_genome/size
reference_genome/size_ratio

sample_genome_size

Formula: Fail if
|sample_genome_size  - reference_genome_size| / reference_genome_size > genome_size_ratio 
Subject: Sample contig count
Issue: Too many contigs (>200)
Implication: 
Poor assembly?
Wrong reference genome?

From quast, command line script, or use RC to count the contigs directly in contigs.fasta

Input: report/contigs/count

Formula: Fail if count > 200
Subject: Sample contig lengths
Issue: Insufficient long contigs
Implication: 
Not matching to correct genome?

Input: report/contigs/lengths (array)

Formula: Fail if N50 < 200kb
Subject: Sample contig lengths
Issue: Insufficient minimum contig length
Implication: 
Gene annotation will be faulty

Assumption: Most genes are ~1k in length, so a 2 k threshold allows most of genome to be annotated reliably.

Input: report/contigs/lengths

Formula: Fail if N99 < 2kb

Not Implemented YET:
number of break points compared to reference genome
Quast: rearrangements or break points = assembly reordering of segments.
depending on organism (recombination)



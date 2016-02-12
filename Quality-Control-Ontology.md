The RCQC interpreter's output JSON report for quality control can be easily augmented with references to ontology terms.  We have been adding terms to the soon-to-be-released [GenEpiO](https://github.com/Public-Health-Bioinformatics/IRIDA_ontology) ontology to cover QC metrics like N50 and contig length checks - to see for example if an assembly's contigs are too small for protein recognition, or if the assembly size doesn't match a reference genome size well enough.  The [JSON-LD](http://json-ld.org) (linked data) is perfect for this kind of annotation.  One simply adds a "@context" JSON element to the report, and within that each report term can be mapped to its ontology equivalent.  The exact mapping of report names of course depends on the report in question.  We will be providing a mapping from the various QC report types given on the Recipe pages.
```
{
  "@context": {
        "date": "http://purl.obolibrary.org/obo/IAO_0000416",
        "contigs": "http://purl.obolibrary.org/obo/SO_0001462",
        "genome_size_ratio": "http://purl.obolibrary.org/obo/GenEpiO_0001563",
        "genome_size_ratio_QC_threshold": "http://purl.obolibrary.org/obo/GenEpiO_0001564",
        "assembly_genome_size": "http://purl.obolibrary.org/obo/GenEpiO_0001561",
        "reference_genome_size": "http://purl.obolibrary.org/obo/GenEpiO_0001560",
        "reference_genome_identifier": "http://purl.obolibrary.org/obo/GenEpiO_0001562",
        "contig_N50": "http://purl.obolibrary.org/obo/OBI_0001941",
        "contig_N50_QC_threshold": "http://purl.obolibrary.org/obo/GenEpiO_0001565",
        "contig_N99": "http://purl.obolibrary.org/obo/GenEpiO_0001570",
        "contig_N99_QC_threshold": "http://purl.obolibrary.org/obo/GenEpiO_0001566",
        "contig_count": "http://purl.obolibrary.org/obo/GenEpiO_0000093",
        "contig_count_QC_threshold": "http://purl.obolibrary.org/obo/GenEpiO_0001571"
    },
    "contigs": {
        "contig_lengths": [128, 151, ... 426460, 427122, 1924249 ],
        "contig_N50": 427122,
        "contig_N50_QC_threshold": 200000,
        "contig_N99": 8542,
        "contig_N99_QC_threshold": 2000,
        "contig_count": 44,
        "contig_count_QC_threshold": 200,
        "reference_genome_identifier": "serovar Typhimurium LT2",
        "reference_genome_size": 4857000,
        "assembly_genome_size": 4615592,
        "genome_size_ratio": 0.04970310891496809,
        "genome_size_ratio_QC_threshold": 0.10000000000000001,
    },
    "date": "2016-02-05 01:42",
    ...
}
```

The above report can then be transformed (e.g. using server side code like https://github.com/RDFLib/rdflib-jsonld, or using online [EasyRDF](http://www.easyrdf.org/converter) ) to obtain the ontology-coded data’s RDF equivalent.  (No attention has been paid to providing the report record itself with an identifier). 

```
<?xml version="1.0" encoding="utf-8" ?>
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:ns0="http://purl.obolibrary.org/obo/">
  <rdf:Description rdf:nodeID="genid1">
    <ns0:IAO_0000416 rdf:datatype="http://www.w3.org/2001/XMLSchema#string">2016-02-09 07:39</ns0:IAO_0000416>
    <ns0:SO_0001462>
      <rdf:Description>
        <ns0:GenEpiO_0000093 rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">44</ns0:GenEpiO_0000093>
        <ns0:GenEpiO_0001560 rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">4857000</ns0:GenEpiO_0001560>
        <ns0:GenEpiO_0001561 rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">4615592</ns0:GenEpiO_0001561>
        <ns0:GenEpiO_0001562 rdf:datatype="http://www.w3.org/2001/XMLSchema#string">serovar Typhimurium LT2</ns0:GenEpiO_0001562>
        <ns0:GenEpiO_0001563 rdf:datatype="http://www.w3.org/2001/XMLSchema#double">4.970310891496809E-2</ns0:GenEpiO_0001563>
        <ns0:GenEpiO_0001564 rdf:datatype="http://www.w3.org/2001/XMLSchema#double">1.0E-1</ns0:GenEpiO_0001564>
        <ns0:GenEpiO_0001565 rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">200000</ns0:GenEpiO_0001565>
        <ns0:GenEpiO_0001566 rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">2000</ns0:GenEpiO_0001566>
        <ns0:GenEpiO_0001570 rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">8542</ns0:GenEpiO_0001570>
        <ns0:GenEpiO_0001571 rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">200</ns0:GenEpiO_0001571>
        <ns0:OBI_0001941 rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">427122</ns0:OBI_0001941>
      </rdf:Description>
    </ns0:SO_0001462>
  </rdf:Description>
</rdf:RDF>
```

The following QC metrics are being implemented in the IRIDA assembly/annotation pipeline.  Separate tables have been included for each RC tool instance in the workflow:

*Terminology issue: size vs. length?  Size is multi-dimensional; length is distance, more precise.*

| Name |   |   |
| --- | --- | --- | 
| **Sample assembly size** | Issue | '''Too small / large (compared to species average)
| | Implication | Wrong reference genome / Poor depth of coverage?''' 
| | Algorithm | Sum up all contig lengths (before or after filtering for repeats) and compare to appropriate reference genome.  E.g. salmonella: 4.5m nucleotides +/- 3% missing coverage.  Where reference genome is not very similar: relaxed range 6% to 10%.  E.g. e-coli sub-species.  Genome taxonomic id should be mapped to tolerance percentage.
| | Pipeline design | Find closest genome, then assess genome size.  Source: built-in list
| | Input | reference_genome/size
| | Input | reference_genome/size_ratio
| | Input | sample_genome_size
| | Formula | Fail if abs(sample_genome_size - reference_genome_size) / reference_genome_size > genome_size_ratio 
| **Sample contig count**
| | Issue | Too many contigs (>200)
| | Implication | Poor assembly? Wrong reference genome?
| | Algorithm | If this isn't already calculated from some package like QUAST, then count the contigs directly in the assembly's contigs FASTA file.
| | Input | report/contigs/count
| | Formula | Fail if count > 200
| **Sample contig lengths**
| | Issue | Insufficient long contigs
| | Implication | Not matching to correct genome?
| | Input | report/contigs/lengths (array)
| | Algorithm | Uses the contig N50 length algorithm to find out which contig contains threshold at which half the assembly length is reached, and how long that contig is.  The contigs are ordered from largest to smallest.
| | Formula | Fail if N50 < 200kb
| **Sample contig lengths**
| | Issue | Insufficient minimum contig length
| | Implication | Gene annotation will be faulty
| | Algorithm | Most genes are ~1k in length, so if 99% of an assembly's nucleotide length is explained by contigs that are 2k bp or larger this allows most of genome to be annotated reliably.  (N50 should also be included as a constraint since it ensures that there are much longer contigs in the first place.)
| | Input | report/contigs/lengths
| | Formula | Fail if N99 < 2kb

Not implemented yet:
number of break points compared to reference genome
Quast: rearrangements or break points = assembly reordering of segments depending on organism (recombination)
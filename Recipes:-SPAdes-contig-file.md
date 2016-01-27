This example shows that RCQC even has the capability to calculate a genome length by directly scanning through a fasta contig file.  It opens and iterates through the SPAdes contig file, reading each line (beginning with ">") that indicates a fasta description; it matches text to the "length_XXXX" number imbedded in that line, adds the number part to an array.  Next, the numbers in this array are summed, placed in a report/contigs/contig_length variable, and quality control rules are executed.

One may be able to get the same information from a different source, such as QUAST, or as a precalculated sum.  This example just demonstrates how it can be done in RCQC.

The contig file looks like:
```
>damion_test_44 length_128_cov_1841_ID_87
CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC
CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC
CCCCCCCC
>damion_test_42 length_172_cov_3.04444_ID_83
TGAAACCTAACTGAATAGTGACTTATAAGTACGCCTGAAAACAGGAATTTGGCTCCTCTG
ACTGGACTCGAACCAGTGACATACGGATTAACAGTCCGCCGTTCTACCGACTGAACTACA
GAGGAATTGTTTCAACGAGGCGCATAATACTGGGCCCGCTATAACGTGTCAA
>damion_test_41 length_221_cov_7.37234_ID_81
AGGCGTTATTGGCGCAGCCAGTTTGGACACGGACAGCGCGCAAAAACCGGAGCGTACACG
TAGTACGTGAGGATTTTGAGCACTGCCCAGGTCCAAAATGGCAAGTAAAATAGCCCTAAT
GGGATAGGCTCTAAATGCATCGGCTAACTGAGGGCACCCGTATGGCACTCCCCCGCATTA
CCCAAAAAGAGATGACCGAGCGCGAACAGCGCGAACTGAAA
>damion_test_40 length_224_cov_3.03093_ID_79
TGCTATGAATCATATTATTCAATCAGGCATCACCTCATACAGCGCGTATCAAACAGATAA
AGCGCCCACCGGTAGCGCATTGATCTATGTCTCCGCCGTAGATGGCGATAATATTATCGC
CATCTACGGCGGAGACATAGATCAATGCGCTACCGGTGGGCGCTTTATCTGTTTGATACG
CGCTGTATGAGGTGATGCCTGATTGAATAATATGATTCATAGCA
...
```

#####Plain format
```
iterate( readFileByName( contigs-all.fasta ) 
    if( ( getitem( iterator/0/value 0 ) == ">" ) 
        append( regexp( iterator/0/value "length_(?P<value>\d+)_" ) 
        report/contigs/contig_lengths ) 
    ) 
) 

store( fsum( /contig_lengths ) report/contigs/sample_genome_size ) 
store(  
    ( abs( sample_genome_size - reference_genome_size) / reference_genome_size ) 
    report/contigs/genome_size_ratio 
) 

if( ( genome_size_ratio > good_genome_size_ratio ) fail() ) 
store( length( contig_lengths ) report/contigs/count ) 
store( statisticN( contig_lengths 50 ) report/contigs/N50 ) 
store( statisticN( contig_lengths 99 ) report/contigs/N99 ) 
store( sorted( contig_lengths ) contig_lengths ) 
if( N50 < 200000 fail()  ) 
if( N99 < 2000 fail()  ) 
if( report/contigs/count > 200 fail() ) 
writeFile( pageHtml( getHtml( report "My Report Widget" ) ) report.html ) 
iconcat( report_html getHtml( report "My Tool Report" ) ) 
```

#####JSON version
```

{
    "rulesets": [
        {
            "name": "processing",
            "rules": [
                [
                    "iterate",
                    [
                        "readFileByName",
                        "contigs-all.fasta"
                    ],
                    [
                        "if",
                        [
                            [
                                "getitem",
                                "iterator/0/value",
                                0
                            ],
                            "==",
                            ">"
                        ],
                        [
                            "append",
                            [
                                "regexp",
                                "iterator/0/value",
                                "\"length_(?P<value>\\d+)_\""
                            ],
                            "report/contigs/contig_lengths"
                        ]
                    ]
                ],
                [
                    "store",
                    [
                        "fsum",
                        "contig_lengths"
                    ],
                    "report/contigs/sample_genome_size"
                ],
                [
                    "store",
                    [
                        [
                            "abs",
                            [
                                "sample_genome_size",
                                "-",
                                "reference_genome_size"
                            ]
                        ],
                        "/",
                        "reference_genome_size"
                    ],
                    "report/contigs/genome_size_ratio"
                ],
                [
                    "if",
                    [
                        "genome_size_ratio",
                        ">",
                        "good_genome_size_ratio"
                    ],
                    [
                        "fail",
                        "report/job/status"
                    ]
                ],
                [
                    "store",
                    [
                        "length",
                        "contig_lengths"
                    ],
                    "report/contigs/count"
                ],
                [
                    "store",
                    [
                        "statisticN",
                        "contig_lengths",
                        50
                    ],
                    "report/contigs/N50"
                ],
                [
                    "store",
                    [
                        "statisticN",
                        "contig_lengths",
                        99
                    ],
                    "report/contigs/N99"
                ],
                [
                    "store",
                    [
                        "sorted",
                        "contig_lengths"
                    ],
                    "contig_lengths"
                ],
                [
                    "if",
                    [
                        "N50",
                        "<",
                        200000
                    ],
                    [
                        "fail",
                        "report/job/status"
                    ]
                ],
                [
                    "if",
                    [
                        "N99",
                        "<",
                        2000
                    ],
                    [
                        "fail",
                        "report/job/status"
                    ]
                ],
                [
                    "if",
                    [
                        "report/contigs/count",
                        ">",
                        200
                    ],
                    [
                        "fail"
                    ]
                ],
                [
                    "writeFile",
                    [
                        "pageHtml",
                        [
                            "getHtml",
                            "report",
                            "\"My Report Widget\""
                        ]
                    ],
                    "report.html"
                ],
                [
                    "iconcat",
                    "report_html",
                    [
                        "getHtml",
                        "report",
                        "\"My Tool Report\""
                    ]
                ]
            ]
        }
    ]
}
```
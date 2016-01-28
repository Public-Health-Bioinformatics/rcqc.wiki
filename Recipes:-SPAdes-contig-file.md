This example shows that RCQC even has the capability to calculate a genome length by directly scanning through a fasta contig file.  First it reads in a set of basic parameters for two different reference pathogens.  One of these two rule sections can be executed before moving on to the next "processing" section, which opens and iterates through the SPAdes contig file, reading each line (beginning with ">") that indicates a fasta description; it matches text to the "length_XXXX" number imbedded in that line, adds the number part to an array.  Next, the numbers in this array are summed, placed in a report/contigs/contig_length variable, and quality control rules are executed.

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

#####Plain format: reference genome section
Plain format rules can be entered into the Galaxy RCQC "modify rule section" input directly.

    report_calc.py -H "/galaxy_data/production1/files/006/dataset_6860.dat" -f "/galaxy_data/production1/job_working_directory/004/4704/dataset_6860_files" -i " /galaxy_data/production1/files/005/dataset_5927.dat:flash.log:txt /galaxy_data/production1/files/006/dataset_6472.dat:contigs-all.fasta:fasta " -r "/galaxy_data/production1/files/006/dataset_6825.dat" -e "settings-salmonella,processing" -c "/galaxy_data/production1/job_working_directory/004/4704/tmp6n7dRB"

```
store(4857000 report/contigs/reference_genome_size )
store("serovar Typhimurium LT2" report/contigs/reference_genome )
store(0.1 report/contigs/good_genome_size_ratio )
```
or
```
store(5324560 report/contigs/reference_genome_size )
store("E. coli ATCC 35150 NalR" eport/contigs/reference_genome )
store(ASM93507v1 report/contigs/reference_genome_assembly )
store(0.3 report/contigs/good_genome_size_ratio )
```

#####Plain format: process rule section
```
iterate( readFileByName( contigs-all.fasta ) 
    if( ( getitem( iterator/0/value 0 ) == ">" ) 
        append( regexp( iterator/0/value "length_(?P<value>\d+)_" ) 
        report/contigs/contig_lengths ) 
    ) 
) 

store( fsum( contig_lengths ) report/contigs/sample_genome_size ) 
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
            "name": "settings-salmonella",
            "rules": [
                [
                    "store",
                    4857000,
                    "report/contigs/reference_genome_size"
                ],
                [
                    "store",
                    "serovar Typhimurium LT2",
                    "report/contigs/reference_genome"
                ],
                [
                    "store",
                    0.10000000000000001,
                    "report/contigs/good_genome_size_ratio"
                ]
            ]
        },
        {
            "name": "settings-ecoli",
            "rules": [
                [
                    "store",
                    5324560,
                    "report/contigs/reference_genome_size"
                ],
                [
                    "store",
                    "\"E. coli ATCC 35150 NalR\"",
                    "report/contigs/reference_genome"
                ],
                [
                    "store",
                    "ASM93507v1",
                    "report/contigs/reference_genome_assembly"
                ],
                [
                    "store",
                    0.29999999999999999,
                    "report/contigs/good_genome_size_ratio"
                ]
            ]
        },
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
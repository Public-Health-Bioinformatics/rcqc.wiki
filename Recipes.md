###Index

1. [FLASH log file](#flash-log-file)
1. [FastQC report](#fastqc-report)
1. [SPAdes contig file](#spades-contig-file)

***

###FLASH log file
This code demonstrates the extraction of field data from one "Read combination statistics:" section of a flash log file, and writing the resulting report data structure to both an HTML report and a tab-delimited file.  The last line appends the same HTML report to the content of the tool's output HTML page if one was selected.

#####Plain format
```
store( loadFileByName( flash.log ) file/flash/flash_text ) 
store( 
    "\\[FLASH]\\s*(?P<name>\\w+[\\s\\w]*):\\s*(?P<value>[^\\n]*)"
    myregexpressions/re_flash_param 
) 
store( 
    regexp( 
        section( flash_text "Read combination statistics:" "Writing histogram files." ) 
        re_flash_param 
        underScore
    )
    report/flash/parameters/{name}
) 

writeFile( pageHtml( getHtml( report "My Report Widget" ) ) report.html ) 
writeFile( getTabular( report/flash/parameters )  tabular_report.tab ) 
iconcat( report_html getHtml( report "My Tool Report" ) ) 
```

#####JSON format
```
{
    "rulesets": [
        {
            "name": "processing",
            "rules": [
                [
                    "store",
                    [
                        "loadFileByName",
                        "flash.log"
                    ],
                    "file/flash/flash_text"
                ],
                [
                    "store",
                    "\\[FLASH]\\s*(?P<name>\\w+[\\s\\w]*):\\s*(?P<value>[^\\n]*)",
                    "myregexpressions/re_flash_param"
                ],
                [
                    "store",
                    [
                        "regexp",
                        [
                            "section",
                            "flash_text",
                            "Read combination statistics:",
                            "Writing histogram files."
                        ],
                        "re_flash_param",
                        "nameUnderScore"
                    ],
                    "report/flash/parameters/{name}"
                ],
                [
                    "writeFile",
                    [
                        "pageHtml",
                        [
                            "getHtml",
                            "report",
                            "My Report Widget"
                        ]
                    ],
                    "report.html"
                ],
                [
                    "writeFile",
                    [
                        "getTabular",
                        "report/flash/parameters"
                    ],
                    "tabular_report.tab"
                ],
                [
                    "iconcat",
                    "report_html",
                    [
                        "getHtml",
                        "report",
                        "My Tool Report"
                    ]
                ]
            ]
        }
    ]
}
```

###FastQC report

This example shows how to text-mine every field and table of data within a FastQC report, converting it into JSON format in the process.  The short form (which can be entered into Galaxy directly) is followed by the JSON encoded version.

minimal whitespace needs to occur between parameters.

#####Plain
```
store( loadFileByName( "FastQC report" ) temp/FastQC ) 
store( 
    regexp( FastQC "##FastQC\s*(?P<value>\d+(.\d+)*)" ) 
    report/FastQCVersion 
) 
iterate( 
         regexp( FastQC "<<(?s)(?!END_MODULE)(?P<name>[^\t]+)\t(?P<state>\w+)\n(?P<value>[^>]*)>>;END_MODULE" camelCase ) 
         store( report/FastQC_Sections/{iterator/0/name} tmp/fqbase ) 
         store( iterator/0/state {fqbase}/state ) 
         if( 
             ( not sequenceIncludes( ( basicStatistics overrepresentedSequences ) iterator/0/name ) ) 
             append( 
                 importTabular( iterator/0/value camelCase iif( iterator/0/name == sequenceDuplicationLevels 1 0 ) ) 
                 {fqbase}/table 
             ) 
         ) 
         if( 
             iterator/0/name == basicStatistics 
             store( 
                 regexp( iterator/0/value "\n(?!#)(?P<name>[^\t]+)\t(?P<value>[^\t]+)" camelCase ) 
                 {fqbase}/{name}
             ) 
         ) 
         if(
             iterator/0/name == sequenceDuplicationLevels 
             store( 
                 regexp( iterator/0/value "(?P<name>#Total Duplicate Percentage)\t(?P<value>[^\t\n]+)" camelCase ) 
                 {fqbase}/{name} 
             ) 
         ) 
    ) 
    writeFile( 
          pageHtml( getHtml( report ) "My Report Widget" ) 
          report.html
    ) 
```

#####JSON
```
{
    "rulesets": [
        {
            "name": "processing",
            "rules": [
                [
                    "store",
                    [
                        "loadFileByName",
                        "\"FastQC report\""
                    ],
                    "temp/FastQC"
                ],
                [
                    "store",
                    [
                        "regexp",
                        "FastQC",
                        "\"##FastQC\\s*(?P<value>\\d+(.\\d+)*)\""
                    ],
                    "report/FastQCVersion"
                ],
                [
                    "note",
                    "Above matches ##FastQC  X.X.X"
                ],
                [
                    "iterate",
                    [
                        "regexp",
                        "/FastQC",
                        "\">>(?s)(?!END_MODULE)(?P<name>[^\\t]+)\\t(?P<state>\\w+)\\n(?P<value>[^>]*)>>END_MODULE\"",
                        "camelCase"
                    ],
                    [
                        "store",
                        "report/FastQC_Sections/{iterator/0/name}",
                        "tmp/fqbase"
                    ],
                    [
                        "store",
                        "iterator/0/state",
                        "{fqbase}/state"
                    ],
                    ["if", ["not", ["sequenceIncludes", ["basicStatistics", "overrepresentedSequences"], "iterator/0/name"]], 
                        ["append",
                            [
                                "importTabular",
                                "iterator/0/value",
                                "camelCase",
                                ["iif","iterator/0/name", "==", "sequenceDuplicationLevels", 1, 0]
                            ],
                            "{fqbase}/table"
                        ]
                    ],
                    ["if", "iterator/0/name", "==", "basicStatistics", 
                        [
                            "store",
                            [
                                "regexp",
                                "iterator/0/value",
                                "\"\\n(?!#)(?P<name>[^\\t]+)\\t(?P<value>[^\\t]+)\"",
                                "camelCase"
                            ],
                            "{fqbase}/{name}"
                        ]
                    ],
                    ["if", "iterator/0/name","==","sequenceDuplicationLevels",
                        [
                            "store",
                            [
                                "regexp",
                                "iterator/0/value",
                                "\"(?P<name>#Total Duplicate Percentage)\\t(?P<value>[^\\t\\n]+)\"",
                                "camelCase"
                            ],
                            "{fqbase}/{name}"
                        ]
                    ]
                ],
              
                [
                    "writeFile",
                    [
                        "pageHtml",
                        [
                            "getHtml",
                            "report"
                        ],
                        "\"My Report Widget\""
                    ],
                    "report.html"
                ]
            ]
        }
    ]
}
```


###SPAdes contig file
This example opens and iterates through the SPAdes contig file, reading each line (beginning with ">") that indicates a fasta description; it matches text to the "length_XXXX" number imbedded in that line, adds the number part to an array.  Next, the numbers in this array are summed, placed in a report/contigs/contig_length variable, and quality control rules are executed.

#####Plain verison
```
iterate( readFileByName( contigs-all.fasta ) 
    if( ( getitem( iterator/0/value 0 ) == ">" ) 
        append( regexp( iterator/0/value length_(?P&lt;value&gt;\d+)_ ) 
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
if(  ( N50 &lt; 200000 ) fail()  ) 
if(  ( N99 &lt; 2000 ) fail()  ) 
if(  ( report/contigs/count &gt; 200 ) fail() ) 
writeFile( pageHtml( getHtml( report My Report Widget ) ) report.html ) 
iconcat( report_html getHtml( report My Tool Report ) ) 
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
                                "length_(?P<value>\\d+)_"
                            ],
                            "report/contigs/contig_lengths"
                        ]
                    ]
                ],
                [
                    "store",
                    [
                        "fsum",
                        "/contig_lengths"
                    ],
                    "report/contigs/sample_genome_size"
                ],
                [
                    "store",
                    [
                        [
                            "abs",
                            [
                                "/sample_genome_size",
                                "-",
                                "/reference_genome_size"
                            ]
                        ],
                        "/",
                        "/reference_genome_size"
                    ],
                    "report/contigs/genome_size_ratio"
                ],
                [
                    "if",
                    [
                        "/genome_size_ratio",
                        ">",
                        "/good_genome_size_ratio"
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
                        "/contig_lengths"
                    ],
                    "report/contigs/count"
                ],
                [
                    "store",
                    [
                        "statisticN",
                        "/contig_lengths",
                        50
                    ],
                    "report/contigs/N50"
                ],
                [
                    "store",
                    [
                        "statisticN",
                        "/contig_lengths",
                        99
                    ],
                    "report/contigs/N99"
                ],
                [
                    "store",
                    [
                        "sorted",
                        "/contig_lengths"
                    ],
                    "/contig_lengths"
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
                            "My Report Widget"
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
                        "My Tool Report"
                    ]
                ]
            ]
        }
    ]
}
```
NOTE: IN DEVELOPMENT:  FROM THIS EXAMPLE WE SEE BETTER FIELD DETECTION NEEDS TO OCCUR WITH TABULAR DATA.

#####Example Data
Below is a listing of the quast32_transposed_example.tsv data:

As the Quast report says, 'All statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs).'
```
...coming soon...

```

This gets converted to:
![Quast Report]()

#####Plain format
```
store (loadFileByName( Quast_report) data )
append ( importTabular( data camelCase) report/table )
writeFile ( pageHtml( getHtml(report) "Quast Report" ) "Quast_report.html")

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
                        "Quast_report"
                    ],
                    "data"
                ],
                [
                    "append",
                    [
                        "importTabular",
                        "data",
                        "camelCase"
                    ],
                    "report/table"
                ],
                [
                    "writeFile",
                    [
                        "pageHtml",
                        [
                            "getHtml",
                            "report"
                        ],
                        "\"Quast Report\""
                    ],
                    "\"Quast_report.html\""
                ]
            ]
        }
    ]
}
```
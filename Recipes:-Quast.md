#####Example Data
Below is a listing of the quast32_transposed_example.tsv data:

As the Quast report says, 'All statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs).'
```
Assembly # contigs (>= 0 bp) # contigs (>= 1000 bp) # contigs (>= 5000 bp) # contigs (>= 10000 bp) # contigs (>= 25000 bp) # contigs (>= 50000 bp) Total length (>= 0 bp) Total length (>= 1000 bp) Total length (>= 5000 bp) Total length (>= 10000 bp) Total length (>= 25000 bp) Total length (>= 50000 bp) # contigs Largest contig Total length GC (%) N50 N75 L50 L75 # N's per 100 kbp
1-Kox001 520 139 98 80 57 39 6608079 6421862 6332374 6195973 5827096 5187925 322 413178 6528417 55.54 120161 62579 16 34 0.00
2-Kox002 442 137 97 79 56 38 6573546 6428125 6342233 6205426 5850783 5204060 275 412743 6508591 55.55 120158 64364 16 33 0.00
3-Kox001 326 29 20 20 17 14 5873377 5724440 5705931 5705931 5652762 5549402 194 957106 5816081 55.89 565928 355027 4 7 0.00
4-Kox002 279 88 55 46 34 27 6504542 6412285 6331760 6265390 6043419 5805297 181 779419 6463459 54.63 305688 118876 7 15 0.00
5-Kox003 182 56 37 30 26 19 6047959 5989521 5944097 5889236 5818812 5562578 106 1151345 6019469 54.94 346851 198949 5 11 0.00
6-Kox004 140 50 35 33 30 24 6056651 6018111 5990299 5975726 5926233 5720099 73 1087426 6032051 54.98 329844 168769 7 13 0.00

```
This gets converted to Json data:
```
{
    "title": "RCQC Quality Control Report",
    "tool_version": "0.0.7",
    "job": {
        "status": "ok"
    },
    "quality_control": {
        "status": "ok"
    },
    "date": "2016-02-07 04:37",
    "table": [
        {
            "ROW": 0,
            "assembly": "1-Kox001",
            "countContigs0Bp": 520,
            "countContigs1000Bp": 139,
            "countContigs5000Bp": 98,
            "countContigs10000Bp": 80,
            "countContigs25000Bp": 57,
            "countContigs50000Bp": 39,
            "totalLength0Bp": 6608079,
            "totalLength1000Bp": 6421862,
            "totalLength5000Bp": 6332374,
            "totalLength10000Bp": 6195973,
            "totalLength25000Bp": 5827096,
            "totalLength50000Bp": 5187925,
            "countContigs": 322,
            "largestContig": 413178,
            "totalLength": 6528417,
            "gcPercent": 55.539999999999999,
            "n50": 120161,
            "n75": 62579,
            "l50": 16,
            "l75": 34,
            "countNSPer100Kbp": 0.0
        },
        {
            "ROW": 1,
            "assembly": "2-Kox002",
            "countContigs0Bp": 442,
            "countContigs1000Bp": 137,
            "countContigs5000Bp": 97,
         ...
```
and an HTML report:
![Quast report](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/Quast_report.png)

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
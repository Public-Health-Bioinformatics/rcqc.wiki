This code demonstrates the extraction of field data from one "Read combination statistics:" section of a flash log file, and writing the resulting report data structure to both an HTML report and a tab-delimited file.  The last line appends the same HTML report to the content of the tool's output HTML page if one was selected.  This is the file the code is working on:
```
[FLASH] Starting FLASH v1.2.9
[FLASH] Fast Length Adjustment of SHort reads
[FLASH]  
[FLASH] Input files:
[FLASH]     /data/irida/data/sequence/30/1/15-2694_S17_L001_R1_001.fastq.gz
[FLASH]     /data/irida/data/sequence/31/1/15-2694_S17_L001_R2_001.fastq.gz
[FLASH]  
[FLASH] Output files:
[FLASH]     ./out.extendedFrags.fastq
[FLASH]     ./out.notCombined_1.fastq
[FLASH]     ./out.notCombined_2.fastq
[FLASH]     ./out.hist
[FLASH]     ./out.histogram
...
[FLASH]  
[FLASH] Read combination statistics:
[FLASH]     Total reads:      298041
[FLASH]     Combined reads:   182338
[FLASH]     Uncombined reads: 115703
[FLASH]     Percent combined: 61.18%
[FLASH]  
[FLASH] Writing histogram files.
[FLASH]  
[FLASH] FLASH v1.2.9 complete!
[FLASH] 1.723 seconds elapsed
```

#####Plain format
file/flash/flash_text contains the flash.log text.
myregexpressions/re_flash_param contains the regular expression as a string constant.  regexp() iterates through each matched regular expression group {name} and {value} , returning them one by one to the calling store() function, yielding  report/flash/parameters/{name} = {value}.  HTML and tabular reports are written.  Finally the iconcat() function gets the same HTML report content to the HTML index page (that outlines the output folder content - this is handy in Galaxy when the RCQC tool is used there.)

```
store( loadFileByName( flash.log ) file/flash/flash_text ) 
store( 
    "\[FLASH]\s*(?P<name>\w+[\s\w]*):\s*(?P<value>[^\n]*)"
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
That code produces a report:

![Figure 2 - Rule section selection](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/flash_report.png)

And generates the following report data:

```
{
    "date": "2016-01-30 01:14",
    "job": {
        "status": "ok"
    },
    "quality_control": {
        "status": "ok"
    },
    "table": [
        {
            "ROW_NUM": 0,
            "assembly": "BC13-Kox001",
            "contigs": 322,
            "contigsBp": 39,
            "gc": 55.539999999999999,
            "l": 34,
            "largestContig": 413178,
            "n": 62579,
            "nSPerKbp": 0.0,
            "totalLength": 6528417,
            "totalLengthBp": 5187925
        },
        {
            "ROW_NUM": 1,
            "assembly": "BC13-Kox002",
            "contigs": 275,
            "contigsBp": 38,
            "gc": 55.549999999999997,
            "l": 33,
            "largestContig": 412743,
            "n": 64364,
            "nSPerKbp": 0.0,
            "totalLength": 6508591,
            "totalLengthBp": 5204060
        },
        {
            "ROW_NUM": 2,
            "assembly": "BC14-Kox001",
            "contigs": 194,
            "contigsBp": 14,
            "gc": 55.890000000000001,
            "l": 7,
            "largestContig": 957106,
            "n": 355027,
            "nSPerKbp": 0.0,
            "totalLength": 5816081,
            "totalLengthBp": 5549402
        },
        ...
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
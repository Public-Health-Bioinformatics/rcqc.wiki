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
This corresponds to the following program execution diagram:
![FLASH file iteration](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/re_function_calls.png)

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

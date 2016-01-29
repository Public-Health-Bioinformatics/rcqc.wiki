This example shows how to text-mine every field and table of data within a FastQC report, converting it into a memory resident data structure, and finally, outputing an HTML report of this content.  The short form (which can be directly entered into the Galaxy RCQC tool's "Modify rule section > Add rule(s) in format ..." input area) is followed by the JSON encoded version which is the file format that rules are converted to.

This is the beginning of an example FastQC file on which the program is run:

```
##FastQC        0.10.1
>>Basic Statistics      pass
#Measure        Value   
Filename        ASM-51_S1_L001_R1_001.fastq.gz  
File type       Conventional base calls 
Encoding        Sanger / Illumina 1.9   
Total Sequences 562152  
Filtered Sequences      0       
Sequence length 35-251  
%GC     38      
>>END_MODULE
>>Per base sequence quality     pass
#Base   Mean    Median  Lower Quartile  Upper Quartile  10th Percentile 90th Percentile
1       32.82862997908039       33.0    32.0    34.0    32.0    34.0
2       33.06804921088958       33.0    33.0    34.0    32.0    34.0
3       33.245504774509385      33.0    33.0    34.0    32.0    34.0
4       33.33328708249726       34.0    33.0    34.0    32.0    35.0
5       33.22428275626521       34.0    33.0    34.0    32.0    35.0
6       36.07157316882267       37.0    37.0    37.0    33.0    37.0
7       35.53404595198452       37.0    37.0    37.0    33.0    37.0
```

After text-mining, the HTML report below is generated.  It has field labels captured and transformed into camel case.  It can also (if desired) contain the tabular data itself.  On-screen, the report below expands sections when a user mouses over them.

![Figure 1 - Rule sections](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/fastqc_report.png)


The beginning of the equivalent JSON output data looks like:
```
{
    "FastQCVersion": "0.10.1",
    "FastQC_Sections": {
        "basicStatistics": {
            "encoding": "Sanger / Illumina 1.9",
            "fileType": "Conventional base calls",
            "filename": "ASM-51_S1_L001_R1_001.fastq.gz",
            "filteredSequences": 0,
            "gc": 38,
            "sequenceLength": "35-251",
            "state": "pass",
            "totalSequences": 562152
        },
        "kmerContent": {
            "state": "warn",
            "table": [
                {
                    "ROW_NUM": 0,
                    "count": 277935,
                    "maxObsExpPosition": 1,
                    "obsExpMax": 5.6858630000000003,
                    "obsExpOverall": 1.9985200000000001,
                    "sequence": "CTTCT"
                },
                {
                    "ROW_NUM": 1,
                    "count": 377950,
                    "maxObsExpPosition": 1,
                    "obsExpMax": 5.8011730000000004,
                    "obsExpOverall": 1.6740986,
                    "sequence": "GTTTT"
                },
                {
                    "ROW_NUM": 2,
                    "count": 57935,
                    "maxObsExpPosition": 9,
                    "obsExpMax": 6.4986762999999996,
                    "obsExpOverall": 1.6652571,
                    "sequence": "CCGCG"
                },
                ...
```

#####Plain format
The program below is executed as follows:

    rcqc.py -H "[path to output HTML report file]" -i "fastqc_report.txt:FastQC report:txt" -r "[Path to rule file below]"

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

Notes about coding variables and constants:
* Minimal whitespace needs to occur between parameters.  Commas are not used as delimiters.
* A parameter is considered numeric if it can be parsed that way - but numbers will be considered strings if quoted.
* Parameters should be quoted if they are strings that contain brackets or spaces that would confuse their interpretation as such.  This is often true of regular expressions.
* Textual parameters like "foo" are looked-up to see if they exist in RCQC's variable namespace.  If they don't exist there then they are interpreted as string constants.  (If there is a conflict - if a string parameter is being looked up as a stored variable when it should be a constant, just put it in quotes; otherwise one doesn't really need to use quotes.)

#####JSON
Pretty-printing makes the JSON version look longer but content-wise it is about the same.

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
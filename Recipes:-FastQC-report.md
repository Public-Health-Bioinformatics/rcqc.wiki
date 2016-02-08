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
...
240-249	33.148434821661525	37.0	32.4	37.0	18.6	38.0
250-251	30.435592905221178	35.0	24.0	37.0	14.5	37.5
>>END_MODULE
>>Per sequence quality scores	pass
#Quality	Count
2	339.0
3	0.0
..
37	216191.0
38	184870.0
>>END_MODULE
>>Per base sequence content	fail
#Base	G	A	T	C
1	36.82506456774763	26.406829318652292	14.519955928396103	22.248150185203976
2	13.658281314245132	24.13098308511907	43.283263292234246	18.927472308401548
3	14.440926073266372	31.626715650937232	35.53762550884369	18.394732766952703
...
240-249	19.48791958402395	30.794914585622983	30.49264038623565	19.224525444117425
250-251	22.427893706987657	36.762808390683126	32.40706171644414	8.40223618588508
>>END_MODULE
>>Per base GC content	fail
#Base	%GC
1	59.07321475295161
2	32.58575362264668
3	32.835658840219075
4	32.55318050668105
5	20.992928251927243
6	32.138273767249956
7	33.92926115985212
8	34.62308632943702
...
240-249	38.712445028141374
250-251	30.830129892872737
>>END_MODULE
>>Per sequence GC content	pass
#GC Content	Count
0	339.0
1	169.5
2	0.0
...
24	507.1666666666607
25	851.3333333333471
26	1339.3333333333196
27	2001.9999999998947
28	2883.0000000001255
29	4233.833333333763
30	5858.166666666034
31	7891.499999997981
32	10400.666666667463
33	13360.166666671807
34	16721.00000000886
35	19716.666666666602
36	22085.66666665931
37	24058.333333319748
38	25127.666666649722
39	25230.833333316023
40	24189.166666652578
41	22015.499999992648
42	19347.000000000786
43	16311.833333343218
...
99	0.0
100	0.0
>>END_MODULE
>>Per base N content	pass
#Base	N-Count
1	0.060303974725696964
2	0.060303974725696964
...
230-239	1.606380866076228E-4
240-249	6.087654925744815E-4
250-251	0.0
>>END_MODULE
>>Sequence Length Distribution	warn
#Length	Count
35-39	1229.0
40-44	1082.0
45-49	1247.0
...
240-244	2107.0
245-249	35169.0
250-252	458379.0
>>END_MODULE
>>Sequence Duplication Levels	warn
#Total Duplicate Percentage	33.380526677723395
#Duplication Level	Relative count
1	100.0
2	24.180109431187212
3	7.019248284656021
...
>>END_MODULE
```

After text-mining, the HTML report below is generated.  It has field and table column labels captured and transformed into camel case.  It contain the tabular data itself.  On-screen, the report below expands sections when a user mouses over them.

![Figure 1 - Rule sections](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/fastqc_report.png)


The beginning of the equivalent JSON output data looks like:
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
    "date": "2016-02-07 04:45",
    "FastQCVersion": "0.10.1",
    "FastQC_Sections": {
        "sequenceDuplicationLevels": {
            "table": [
                {
                    "ROW": 0,
                    "countDuplicationLevel": 1,
                    "relativeCount": 100.0
                },
                {
                    "ROW": 1,
                    "countDuplicationLevel": 2,
                    "relativeCount": 24.180109431187212
                },
                {
                    "ROW": 2,
                    "countDuplicationLevel": 3,
                    "relativeCount": 7.0192482846560207
                },
                {
                    "ROW": 3,
                    "countDuplicationLevel": 4,
                    "relativeCount": 2.2446212075212015
                },
                ...
```

#####Plain format
The program below first loads the entire FastQC file into memory, then extracts the report's version number, and then iterates through each section, converting it into tabular data most of the time, but for a few . is executed as follows:

    rcqc.py -H "[path to output HTML report file]" -i "fastqc_report.txt:FastQC report:txt" -r "[Path to rule file below]"

```
store( loadFileByName( "FastQC report" ) temp/FastQC ) 
store( 
    regexp( FastQC "##FastQC\s*(?P<value>\d+(.\d+)*)" ) 
    report/FastQCVersion 
) 
iterate( 
         regexp( FastQC ">>(?s)(?!END_MODULE)(?P<name>[^\t]+)\t(?P<state>\w+)\n(?P<value>[^>]*)>>END_MODULE" camelCase ) 
         store( report/FastQC_Sections/{iterator/0/name} tmp/fqbase ) 
         store( iterator/0/state {fqbase}/state ) 
         if( 
             not( sequenceIncludes( ( basicStatistics overrepresentedSequences ) iterator/0/name ) ) 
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
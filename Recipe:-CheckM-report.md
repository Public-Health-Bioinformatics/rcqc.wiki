[CheckM](https://github.com/Ecogenomics/CheckM/wiki) provides a variety of quality control related [statistics](https://github.com/Ecogenomics/CheckM/wiki/Reported-Statistics) for "Bins", each bin being a fasta contig/scaffold file.  A typical report looks like:
```
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Bin Id                      Marker lineage            # genomes   # markers   # marker sets   Completeness   Contamination   Strain heterogeneity   Genome size (bp)   # ambiguous bases   # scaffolds   # contigs   N50 (scaffolds)   N50 (contigs)   Longest scaffold (bp)   Longest contig (bp)     GC    GC std (scaffolds > 1kbp)   Coding density   Translation table   # predicted genes   0     1     2    3   4   5+
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Sample______63     c__Gammaproteobacteria (UID4442)      899         312           185           100.00           0.11               0.00               3999935                0                1            1           3999935          3999935             3999935                3999935         51.10              0.00                 86.75                11                 3742         0    310    2    0   0   0
  Sample______73     f__Enterobacteriaceae (UID5124)       134         1172          336           99.98            1.85               0.00               5451137                0                3            3           5064606          5064606             5064606                5064606         51.63              3.44                 87.92                11                 5227         1    1151   19   1   0   0
  Sample______64     f__Enterobacteriaceae (UID5121)       138         1162          336           99.97            2.59              18.18               5823731                0                3            3           5489575          5489575             5489575                5489575         55.63              2.20                 87.11                11                 5488         2    1140   19   1   0   0
  Sample______84     f__Enterobacteriaceae (UID5121)       138         1162          336           99.72            1.31               0.00               5546488                0                3            3           5333411          5333411             5333411                5333411         57.27              5.29                 87.48                11                 5346         5    1147   9    1   0   0
  Sample______66     f__Enterobacteriaceae (UID5121)       138         1162          336           99.68            1.78              33.33               6477598                0                5            5           6071363          6071363             6071363                6071363         55.75              2.51                 87.39                11                 6136         2    1141   18   1   0   0
  Sample______61     f__Enterobacteriaceae (UID5124)       134         1173          336           99.29            0.49               0.00               5258449                0                1            1           5258449          5258449             5258449                5258449         51.82              0.00                 88.36                11                 4834         4    1163   6    0   0   0
  Sample________68   f__Enterobacteriaceae (UID5124)       134         1173          336           99.27            0.51              80.00               4641947                0                1            1           4641947          4641947             4641947                4641947         55.72              0.00                 89.11                11                 4323         10   1158   5    0   0   0
  Sample________69   f__Enterobacteriaceae (UID5124)       134         1173          336           99.22            1.09               0.00               5046123                0                4            4           4726460          4726460             4726460                4726460         55.41              3.31                 89.13                11                 4925         9    1157   7    0   0   0
  Sample________77   f__Enterobacteriaceae (UID5124)       134         1173          336           99.05            1.02              28.57               4903933                0                3            3           4876943          4876943             4876943                4876943         55.61              3.79                 88.65                11                 4687         5    1161   7    0   0   0
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

```
Converting this data yeilds:
```

{
    "tool_version": "0.0.7",
    "title": "RCQC Quality Control Report",
    "job": {
        "status": "ok"
    },
    "date": "2016-02-06 10:18",
    "table": [
        {
            "ROW": 0,
            "binId": "Sample______63",
            "markerLineage": "c__Gammaproteobacteria (UID4442)",
            "countGenomes": 899,
            "countMarkers": 312,
            "countMarkerSets": 185,
            "completeness": 100.0,
            "contamination": 0.11,
            "strainHeterogeneity": 0.0,
            "genomeSizeBp": 3999935,
            "countAmbiguousBases": 0,
            "countScaffolds": 1,
            "countContigs": 1,
            "n50Scaffolds": 3999935,
            "n50Contigs": 3999935,
            "longestScaffoldBp": 3999935,
            "longestContigBp": 3999935,
            "gc": 51.100000000000001,
            "gcStdScaffolds1Kbp": 0.0,
            "codingDensity": 86.75,
            "translationTable": 11,
            "countPredictedGenes": 3742,
            "0": 0,
            "1": 310,
            "2": 2,
            "3": 0,
            "4": 0,
            "5": 0
        },
        {
            "ROW": 1,
            "binId": "Sample______73",
            "markerLineage": "f__Enterobacteriaceae (UID5124)",
            "countGenomes": 134,
            "countMarkers": 1172,
            ...
```
Which is converted into the following HTML report:
![CheckM report](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/CheckM_report.png)

##### Plain format
Note that we have to use the parseFixedWidth() function to extract field data and appropriate column headers from a fixed-width field data file.  This function assumes that each column label is separated from the next by at least 2 spaces. It also skips importing any line that doesn't have space delimiters in it.
```
store (loadFileByName( checkm_markers.txt) data )
append ( importTabular( parseFixedWidth(data) camelCase) report/table )
writeFile ( pageHtml( getHtml(report) "CheckM Report" ) "checkm_report.html")
```
##### JSON format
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
                        "checkm_markers.txt"
                    ],
                    "data"
                ],
                [
                    "append",
                    [
                        "importTabular",
                        [
                            "parseTabular",
                            "data"
                        ],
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
                        "\"CheckM Report\""
                    ],
                    "\"checkm_report.html\""
                ]
            ]
        }
    ]
}
```
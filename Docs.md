###Index
1. [Design goals](#design-goals)
1. [Installation](#installation)
1. [Rule language](#rule-language)
 1. [Rule sections](#rule-sections)
 1. [Namespace](#namespace)
 1. [Top-level namespaces](#top-level)
 1. [Namespace: report](#namespace-report)
 1. [Namespace: report/status](#namespace-reportstatus)
 1. [Location abbreviation](#location-abbreviation)
 1. [Data file input](#data-file-input)
 1. [Data file output](#data-file-output)
 1. [Report daisy-chain](#report-daisy-chain)
 1. [Rule syntax](#rule-syntax)
 1. [Rule customization](#rule-customization)
 1. [Built-in math and string functions](#built-in-math-and-string-functions)
 1. [Conditionals and boolean operators](#conditionals-and-boolean-operators)
 1. [Regular expressions](#regular-expressions)
 1. [Datatype recognition](#datatype-recognition)
 1. [Iteration (looping)](#iteration)
1. [Interpreter](#interpreter)
 1. [Rule modification](#rule-modification)
 1. [Error reporting](#error-reporting)
1. [Workflow engines](#workflow-engines)
 1. [Other top-level namespace locations](#other-top-level-namespace-locations)

***

###Design goals


###Installation


###Rule language

The RC language avoids the cryptic string manipulation syntax of the linux awk and sed commands in favour of python’s “operator” and “built-in” functions, and our own iterative functions which are tuned to extracting and reporting variable data from text files. Determining how much algorithmic prowess an RC language should have - versus how much calculation should be enclosed inside workflow app black boxes - is the rub. 

####Rule sections

Sections of a rule file can be executed at desired points in a workflow.  The screenshot in Figure X partly reveals three sections of a rule file: “settings-salmonella”, “settings-ecoli”, and “processing”.  If a workflow is being given a salmonella sample, then the “settings-salmonella” section would be set to execute, followed by the general “processing” ruleset.  The Report Calc form’s “Rule section execution” selection(s) control this (Figure X); the command line app also has the same control parameter. 

Rules in a section are executed in order.  However, before we detail the rule format, we need to describe the namespace of variables that rules access.

####Namespace

The Report Calc namespace is used by rules to access and set its own in-memory data structure.  The namespace syntax is a variation on the familiar file system **x/y/z** style location path in which each level in a hierarchy is separated by a forward slash.  Any variable can be saved to a namespace location since each branch of this hierarchy is a (python) dictionary supporting alphanumeric names, or is a python list of items.  When assigning a value, for example, stating “store(4857000 report/contigs/reference_genome_size)”, any heretofore missing path level, e.g “contigs/”, is created as a dictionary.  Python dictionary keys allow any string, so this accommodates keys that contain dashes, periods, spaces and semicolons (but we disallow forward slashes because of their use in the namespace syntax).  This conveniently allows most text labels and their values to be copied directly from text files.

####Top-level namespaces

A top-level namespace location is a Report Calc namespace location that doesn’t have any forward slashes (“/”) in it.  One can have as many top-level locations (variables) as desired, but for clarity, they should be named so as not to be confused with function names (like “pow” or “add”).  

####Namespace: report

By convention, a pre-defined “report” entity (actually a python dictionary) exists at the top level.  It has a few preset keys for the report’s date, title and job or quality control status. Report Calc rules can add more key-value pairs to this structure to document a job’s quality control status. 

|Location|Use|
| ------ | ----------- |
|**report**|Overall namespace for generated report.|
|**report/date**|Date and time of report generation.|
|**report/title**|Title of report, by default “Galaxy Report Calc”.|
|**report/tool_version**|Version Id of report_calc tool.|
|**report/job/status**|Status code that rule(s) set; used to control workflow program flow. |
|**report/qc/status**|Status code used to declare overall quality rating. |

This report structure can be viewed directly by an RC function that converts it to HTML:

    writeFile( wrapHtml( getHtml(report) "My Report Widget") report.html)

The example in Figure X shows a file named HTML_Report.html containing extra text-mined QC report/contigs and report/flash key-value pairs that have been added to the report/ namespace. Our general statisticN() function below has been used to calculate the N50 and N99 values (see Fig. X) for an array of assembly contig lengths.

    store( statisticN(contig_lengths 50) report/contigs/N50
    store( statisticN(contig_lengths 99) report/contigs/N99

*As shown we have not yet addressed options for number formatting of significant digits.*

####Namespace: report/status

After all the rules have processed and any output files have been written, if a rule has set the **report/status** location to “fail”, the RCQC app will exit with an error code of 1. This enables jobs to be halted as a result of QC.

####Location abbreviation

If the tailing **z** part of a location is unique, one can use that instead of the whole **x/y/z** part when specifying a function parameter.  For example, once a value for the "report/paired_read/min_overlap_status" location has been set, it can be referred to by "min_overlap_status". The latest use of a store(value, location) function controls where its abbreviation points to.  One exception: paths that end in numeric indexes, like iterator/0, are not accessible by abbreviation.  Use with caution since an abbreviation **z** might have been reset by a different **r/s/z** store action.

####Data file input

In order for the RCQC app to extract particular fields or columns of information from a text file, it must first receive basic information on each file so that it is easy to reference within rules. Report Calc’s command line app receives each file’s path file reference (relative or absolute), file label and file type (suffix) information. These are entered into the namespace as follows:

|Location|Use|
| ------ | --- |
|files/[0..N]|List of all input files.  Each entry is a dictionary (object) having {'file_path':_, 'file_label':_, 'file_type':_} attributes.|
|file_names/[file label]|A lookup dictionary by file label, whose entries point to corresponding file objects above.  (Note, if two files have the same label, only the most recently-set one will have a lookup entry.)|

For example, when the Galaxy Report Calc tool wrapper invokes report_calc.py, it passes a selected dataset from a user’s current history (e.g. “flash.log”) by supplying the following parameter:

    report_calc.py … “/galaxy_data/production1/files/005/dataset_5927.dat:flash.log:txt” ...

This causes the following data structure to be created:

| Namespace location | Value |
| ------------------ | ----- |
|files/0/file_path|/galaxy_data/production1/files/005/dataset_5927.dat|
|files/0/file_label|flash.log|
|files/0/file_type|txt|
|file_names/flash.log|=> files/0|

Now that Report Calc has the basic file system information, a RC rule can use **loadFileByName(flash.log)** to load a file’s entire contents into a namespace location, or it can use **readFileByName(flash.log)** to iterate through a file’s contents line by line (this is covered in Iterators section).  Providing the file type allows us to avoid having to sniff the file to determine whether it should be read in as JSON data, or text data.  

The following example rule looks up the “flash.log” file in the top-level file_names/ list, retrieves its file path, and reads all its text from disk into the namespace “file/flash/flash_text” location:
 
    store( loadFileByName(flash.log) file/flash/flash_text)

In the Galaxy Report Calc form one has the option of selecting one or more datasets individually from one’s history.  A data collection can also be selected - this causes a comma-delimited list of all the files within the collection to be provided in the above [file path:file label:file type] format; these specs are then loaded into the files and file_names locations.

####Data file output

report_calc.py’s output file folder path defines where the tool can create output files. Namespace content can be written there in a few file formats (text, HTML, and JSON) as follows.

With **writeFile()**, if content is a location containing text, that is written, otherwise if content is a dictionary, each key-value pair is written out as a tab delimited pair in a line of the file.

    writeFile([content] [file name])   

The **getTabular()** function aims to create a tab-delimited output data file, possibly with headers.

    writeFile( getTabular([content]) [file name])

* If it is given a dictionary for content, that is written out as with writeFile() directly, one key-value pair per line.
* If it is a list of basic string, numeric or boolean items, each item is written to its own file row (with option of a column header).  
* If it is a list of dictionaries, it assumes the dictionaries all have the same key. The first dictionary’s keys are written in first row of file as column headers.  Then each dictionary’s values are written out as tab-delimited data.

The **getHtml()** function converts any dictionary or list data structure to a potentially hierarchical nested table tag structure, ultimately displaying keys and their values.  **wrapHtml()** provides a basic stand-alone HTML page header and footer.  It has embedded css functionality to dynamically expand and contract nested tables if a user mouses over them.

    writeFile( wrapHtml( getHtml([content])) [file name])

####Report daisy-chain

In order to easily daisy-chain Report Calc output so that particular instances of it can contribute to a larger process report, Report Calc has the simple option of outputting everything in the **report/** namespace, including all subordinate dictionaries and arrays of values, to an output JSON file labeled “**Report Calc - JSON**”.  In the Galaxy workflow editor this file can be selected as an input of a subsequent RC tool instance; to then load that tool’s report data from the previous tool’s, one must add this rule: 

    store(loadFileByName(“Report Calc - JSON”) report)

####Rule syntax

So far, the rule syntax has been presented as a simple “function(parameter …)” form as displayed in the Galaxy Report Calc Tool.  There, for visual and data entry simplicity, function parameters are separated with whitespace, not commas, and quotes only need to be around string parameters that have spaces or parentheses in them.  It takes a slight transformation to get the Galaxy tool’s rule format converted into Report Calc’s native JSON **rule file** format, where each function is coded as an array of [function parameter …] in prefix (aka Polish) notation.  The example below shows part of a rule file with initialization sections for Salmonella and E-coli samples that set-up QC parameters pertinent to those genomes, followed by a processing section ruleset.  One can see that while numeric data should not be quoted in JSON, string data must be.

    {"rulesets": [
        {  "name": "settings-salmonella",
            "rules": [
                ["set", 4857000, "report/contigs/reference_genome_size"],
                ["set", "serovar Typhimurium LT2", "report/contigs/reference_genome"],
                ["set", 0.1, "report/contigs/good_genome_size_ratio"]
            ]
        },
        {  "name": "settings-ecoli",
            "rules": [
                ["set", 5324560, "report/contigs/reference_genome_size"],
                ["set", "E. coli ATCC 35150 NalR", "report/contigs/reference_genome"],
                ["set", "ASM93507v1", "report/contigs/reference_genome_assembly"],
                ["set", 0.3, "report/contigs/good_genome_size_ratio"]
            ]
        },
        {  "name": "processing",
            "rules": [
                …
                ["set", ["truediv", ["abs", ["sub", "/sample_genome_size", "/reference_genome_size"] ], "/reference_genome_size"], "report/contigs/genome_size_ratio"],
                ["if", ["gt", "/genome_size_ratio", "/good_genome_size_ratio"], ["set", "report/job/status", "fail"]],
                …


The JSON format has a few other character formatting caveats (for example, within strings characters like quotes have to be escaped so that rule content doesn’t get confused with JSON encoding).

To start a new rule file, j

Currently, to add a section to an existing rule file, first create (in Galaxy, upload) a JSON file with the appropriate section [{"name":"My section","rules":[... list of rules]}, {"name":"My next section",...] structure.  

####Rule customization

During program development within the context of Galaxy, one may be able to avoid editing the JSON file directly since the Galaxy Report Calc tool has a “Customize” feature that allows one to select a line of the rule file, and append (or replace) any number of rules there.  An option is provided to save the modified ruleset to a new rule file.

####Built-in math and string functions

Rules are mainly expressed in prefix notation where the function comes first, then parameters; however a number of math functions do allow infix notation.  Operator precedence is not enforced; order of operation is carried out left to right, so use brackets to change evaluation ordering.  All math and string functions can be referenced by their python named prefix functions; but “a + b, a - b, a / b, and a * b” can be used directly too.  **NOTE that a space is needed between an operator and its parameters**.  Also note that truediv(a b) is usually needed rather than python’s div(a b) since div() actually rounds fractional remainders down to 0.  For example:

    truediv( abs( sub( /sampleGenomeSize /referenceGenomeSize)) /referenceGenomeSize)

represents:

IMAGE

Also, the “in-place” functions iadd(a b), isub(a b), imul(a b) etc. are available - they will modify the RC namespace location given in the first parameter. 

A sample of the available built-in python math and string functions is shown below; the full list of prefix functions is available in the Galaxy platform tool as well.

| Infix | Prefix |
| --- | --- |
|a + b|add(a b)|
|a - b|sub(a b)|
|a / b|truediv(a b)|
|a * b|mul(a b)|
| | fsum(a b …)|
|b in a|contains(a b)|
| | indexOf(a b)|
|sequences: a + b|concat(a b)|

| Infix | Prefix |
| --- | --- |
|a == b|eq(a b)|
|a != b|ne(a b)|
|a > b|gt(a b)|
|a < b|lt(a b)|
|a >= b|ge(a b)|
|a =< b|le(a b)|
|a and b|and_(a b)|
|a or b|or_(a b)|

Two unary operators are included: abs(a) and neg(a) aka. "-(a)" 

####Conditionals and boolean operators

####Regular expressions

####Datatype recognition

####Iteration (looping)

###Interpreter

####Rule modification

####Error reporting


###Workflow engines


###Other top-level namespace locations

###Notes:

Used http://www.hostmath.com/ for math expression conversion.

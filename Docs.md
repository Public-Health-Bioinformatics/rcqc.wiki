###Index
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
###Installation

... Coming Soon

###Rule language

The RCQC language adopts python’s “operator” and “built-in” functions, and our own iterative functions which are tuned to extracting and reporting variable data from text files.  Rather than using the cryptic string manipulation syntax of the linux awk and sed commands, RCQC relies heavily on pythons iteration mechanism, combined with its findall() regular expression function, which RCQC wraps inside its regexp() function.  

Determining how much algorithmic prowess an RC language should have - versus how much calculation should be enclosed inside workflow app black boxes - is the rub. 

####Rule sections

Sections of a rule file can be executed at desired points in a workflow.  The screenshot below partly reveals three sections of a rule file: “settings-salmonella”, “settings-ecoli”, and “processing”.  If a workflow is being given a salmonella sample, then the “settings-salmonella” section would be set to execute, followed by the general “processing” ruleset.  ![Figure 1 - Rule sections](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/rule_list.png)

The Report Calc form’s “Rule section execution” selection(s) control this; the command line app also has the same control parameter. ![Figure 2 - Rule section selection](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/rule_sections.png)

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
|**report/tool_version**|Version Id of RCQC tool.|
|**report/job/status**|Status code that rule(s) set; used to control workflow program flow. |
|**report/qc/status**|Status code used to declare overall quality rating. |

This report structure can be viewed directly by an RC function that converts it to HTML:

    writeFile( wrapHtml( getHtml(report) "My Report Widget") report.html)

The example below shows a file named HTML_Report.html containing extra text-mined QC report/contigs and report/flash key-value pairs that have been added to the report/ namespace.  (As shown we have not yet addressed options for number formatting of significant digits.)
![Figure 3 - HTML report](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/report_html.png)

Our general statisticN() function below has been used to calculate the N50 and N99 values for an array of assembly contig lengths.

    store( statisticN(contig_lengths 50) report/contigs/N50
    store( statisticN(contig_lengths 99) report/contigs/N99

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

For example, when the Galaxy Report Calc tool wrapper invokes rcqc.py, it passes a selected dataset from a user’s current history (e.g. “flash.log”) by supplying the following parameter:

    rcqc.py … “/galaxy_data/production1/files/005/dataset_5927.dat:flash.log:txt” ...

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

![Figure X - Galaxy file input](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/file_input.png)

####Data file output

rcqc.py’s output file folder path defines where the tool can create output files. Namespace content can be written there in a few file formats (text, HTML, and JSON) as follows.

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

In order to easily daisy-chain RCQC output so that particular instances of it can contribute to a larger process report, RCQC has the simple option of outputting everything in the **report/** namespace, including all subordinate dictionaries and arrays of values, to an output JSON file labeled “**Report Calc - JSON**”.  In Galaxy this is accessed via 

![Figure X - Providing JSON report output to subsequent RCQC apps](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/file_output_report.png)

In the Galaxy workflow editor this file can be selected as an input of a subsequent RC tool instance; to then load that tool’s report data from the previous tool’s, one must add this rule: 

    store(loadFileByName(“Report Calc - JSON”) report)

####Rule syntax

So far, the rule syntax has been presented as a simple “*function(parameter …)*” form as displayed in the Galaxy Report Calc Tool.  There, for visual and data entry simplicity, function parameters are separated with whitespace, not commas, and quotes only need to be around string parameters that have spaces or parentheses in them.  It takes a slight transformation to get the Galaxy tool’s rule format converted into Report Calc’s native JSON **rule file** format, where each function is coded as an array of [function parameter …] in prefix (aka Polish) notation.  The example below shows part of a rule file with initialization sections for Salmonella and E-coli samples that set-up QC parameters pertinent to those genomes, followed by a processing section ruleset.  One can see that while numeric data should not be quoted in JSON, string data must be.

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
                ["set", ["abs", ["sample_genome_size", "-", "reference_genome_size"] ], "/", "reference_genome_size"], "report/contigs/genome_size_ratio"],
                ["if", "genome_size_ratio", ">", "good_genome_size_ratio", ["fail"]],
                …

The JSON format has a few other character formatting caveats (for example, within strings characters like quotes have to be escaped so that rule content doesn’t get confused with JSON encoding).

To start a new rule file, don't select a rule file in the Galaxy form or on command line.  The program will automatically create an empty rule file data structure with a default "processing" rule section. Provide an option to save the rule file to record the modifications you make (via -c parameter or Galaxy tool "modify rule" form input).

Currently, to add a section to an existing rule file, one must modify a JSON rule file.  Insert the appropriate section [{"name":"My section","rules":[... list of rules]}, {"name":"My next section",...] structure.  

####Rule customization

During program development within the context of Galaxy, one may be able to avoid editing the JSON file directly since the Galaxy Report Calc tool has a “Customize” feature that allows one to select a line of the rule file, and append (or replace) any number of rules there.  An option is provided to save the modified ruleset to a new rule file.

####Built-in math and string functions

Rules are mainly expressed in prefix notation where the function comes first, then parameters; however a number of math functions do allow infix notation.  Operator precedence is not enforced; order of operation is carried out left to right, so use brackets to change evaluation ordering.  All math and string functions can be referenced by their python named prefix functions; but “a + b, a - b, a / b, and a * b” can be used directly too.  **NOTE that a space is needed between an operator and its parameters**.  Also, **truediv(a b)**, which in RCQC is represented by infix operator "/", is usually needed rather than python’s div(a b) since div() actually rounds fractional remainders down to 0.  

The infix expression:

    abs( sampleGenomeSize - referenceGenomeSize) / referenceGenomeSize

can also be written as:

    truediv( abs( sub( sampleGenomeSize referenceGenomeSize)) referenceGenomeSize)

and in math notation:

![Figure X - Contig lengths array](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/formula.png)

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

The usual conditionals **if(condition true_consequent ...)** and **iif(condition true_consequent false_consequent ...)** evaluate their condition expression and then decide which of the consequent expressions to evaluate.  The first example below translates to “If the ratio of the size of the sample genome to the reference genome is greater than the good genome size ratio, then set the report status to “fail”.  

    if( genome_size_ratio / good_genome_size_ratio fail() )

Other examples taken from our assembly and annotation pipeline (note that the full path for report/status must be given if it is possible that status hasn’t yet been set.  The "fail()" function below also does the same thing by default):

    if( lt(/N50 200000) store(FAIL report/job/status) )
    if( lt(/N99 2000) fail() )
    if( gt(report/contigs/count 200) fail() )

For convenience, conditionals have been extended to accept more than one function that will be evaluated:

    if(condition true_function1 true_function2 ...)
    iff(condition true_function false_function1 false_function2 ...)

(In the condition expression currently no boolean short circuit functionality is implemented, so if it itself is a boolean expression, then each of its arguments is evaluated fully before the function itself.  

**Also note and_() and or_() functions do bitwise operations on their operands, so unexpected results might occur when using numbers as boolean signals.  VERIFY THIS).**

####Regular expressions

For text mining we offer the stalwart python regular expression text-matching functionality, including the “named group” feature which allows portions of an expression’s matched text to be labeled and stored in a dictionary that has group names for keys.  In this way we extract labeled log file items.  A very helpful tool in this regard is [https://www.debuggex.com](https://www.debuggex.com) which provides a “railroad track” diagram of the python regular expression one is building, as well as real-time testing of the expression.  For example, one regular expression for extracting some of the FLASH (Fast Length Adjustment of SHort reads) application flash.log file text is:

    \[FLASH]\s*(?P<name>\w+[\s\w]*):\s*(?P<value>[^\n]*)

In the debuggex.com form the above expression generates the following diagram:

![Figure X - Contig lengths array](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/re_traintrack.png)

Which is to say, match the text “[FLASH]”, then possibly some whitespace, then one or more alphanumeric words, a colon, possibly more space, and then any other character that isn’t a newline (this includes numbers, periods, commas, etc.).  Make a dictionary with “name” and “value” keys holding the words and tailing text, respectively. 

Note that when entering the regular expression via Galaxy form or directly in a JSON ruleset file, one must escape particular characters, like a backslash “\” and left-bracket “[“.  The following line sets location **myregexpressions/re_flash_param** to the above regular expression string so that we can just reference it as “/re_flash_param” in subsequent functions:

    store(
        "\\[FLASH]\\s*(?P<name>\\w+[\\s\\w]*):\\s*(?P<value>[^\\n]*)" 
        myregexpressions/re_flash_param
    )

An RC rule can apply this expression to a section of the flash.log file text to generate a resulting array containing such name/value pair dictionaries.  Often regular expression work needs to be done within a section of a file so we can plop just that section’s variables under one path of our report.  Although it is possible to write complex regular expressions to match particular sections and do searches for subexpressions within them, we usually just use a **section()** function to retrieve a section of input text beginning and ending with certain phrases.

    store( 
        section( flash_text "Read combination statistics:" "Writing histogram files.") 
        temp/my_param_section
    )

Once section text is isolated, a regular expression can be applied, returning names in the requested underscore format (add a “camelCase” or “underScore” keyword parameter to transform name key appropriately).  The set bracket "{name}" tagging below enables search and replace to specify the final location to store the value in.

    store( regexp(my_param_section re_flash_param underScore)
        report/flash/parameters/{name}
    )

|FLASH log file content in **temp/my_param_section**|Generated python dictionary in **report/flash/parameters**|
| --- | --- |
|[FLASH]     Total reads:      298041|{"combined_reads":182338,
|[FLASH]     Combined reads:   182338|"percent_combined":"61.18%",
|[FLASH]     Uncombined reads: 115703|"total_reads":298041,
|[FLASH]     Percent combined: 61.18%|"uncombined_reads":115703}

The **store()** function above mentions “{name}” in its location parameter.  We have enabled the location path to take python named string substitutions coming from either the namespace in general, or the dictionary that regexp() is providing to store() on a particular iteration.  See the [Iteration](#iteration-looping) section for more details.

Other option flags that normally are appended to a regular expression (e.g. the “i” and “m” in “/hello world/im”) can be implemented using inline python expressions (see http://www.regular-expressions.info/modifiers.html).  To achieve a multiline match, use “(?m)”; to ignore caps, use “(?i)”.

####Datatype recognition

To smooth subsequent arithmetic and conditional processing, regexp() checks to see if its matched “value” key text can validate as a boolean, integer or decimal number, and if so, it is converted to the appropriate python data-type.  Some limitations still apply (percentages are not yet handled automatically for example).  

####Iteration (looping)

Rather than offer workflow programmers fully endowed loop structures, RC only allows python iterator functions which must ultimately loop through some existing linear file or explore some namespace location tree.  Basically an iterator function coughs up (or “yields”) one result for each time that it is called by some other function, and it remembers what state it was in between calls.  Iterable functions can be chained together to offer sophisticated processing with low memory consumption.  We often use iterators that pass dictionaries of name-value keys up the hierarchy of caller iterators, with the possibility of modifying or extending the dictionary along the way.

![Figure X - Regular Expression text mining](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/re_function_calls.png)

The above figure shows a variation on the previous regexp() example.  Basically a 

    store( 
        regexp( 
            readFileByName(flash.log) 
            "\\[FLASH]\\s*(?P<name>\\w+[\\s\\w]*):\\s*(?P<value>[^\\n]*)" 
            underScore
        )
       report/flash/parameters/{name}
    )

function begins with a call to regexp() which calls readFileByName(), which returns a line of the text file, which gets matched for name and value text, which gets stored in the report namespace, and so on for the next call. 

**store()** is handy where every line of the iterator it is processing leads to saving a value to a location.  If some conditional needs to determine whether something is store() or not, then we need to use **iterate([iterator] [fn1] [fn2] …)**, which is similar to python’s “*for item in iterable_object*” construct.  iterate() shares the dictionary results of its first parameter (an iterator function) to one or more remaining functions.  To do this, Report Calc manages a top-level **iterator** namespace location which provides the current dictionary for each executing iterator, distinguished by its function call depth.  In this way functions imbedded at a lower depth can make reference to one of their caller’s iterator dictionaries.  For example, if “iterate()” is the first function in a rule, its depth is 0, and so the dictionary yielded by its iterator is available as “**iterate/0**”.

Consider the extraction of a list of contig lengths from a fasta assembly file below.  

![Figure X - Rule sections](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/contigs_file.png)

An iterator reads a line of text, and if it’s first character is a FASTA description line token ">", then match the line to a “length_[length of contig]” pattern.  The integer is returned and appended to an array called “contig_lengths”. This  one-line function (indentation has been added for legibility) uses two built-in python functions eq(), and getitem().  “iterator/0” is the dictionary currently being returned by readFileByName(), and “iterator/0/value” contains the line of text read.

    iterate( readFileByName(contigs-all.fasta) 
       if( getitem(iterator/0/value 0) == ">") 
          append( 
             regexp(iterator/0/value "length_(?P<value>\\d+)_")        
             report/contigs/contig_lengths
          )
       )
    )

To explain contig_lengths: **append()** takes a given iterator dictionary’s value and appends it to given location, creating that location as a list if necessary.  

![Figure X - Contig lengths array](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/contig_lengths_table.png)

The number of contigs can then be set:

    store( length(contig_lengths) report/contigs/count)

The total length of all contigs can be calculated using python’s fsum(), which sums a numeric array:

    store( fsum(contig_lengths) report/contigs/sample_genome_size

###Interpreter

Minimally, the Report Calc command line interpreter **rcqc.py** receives a file path for writing its progress log to, one output file folder for writing report items to, and a list of input files to text-mine:

    rcqc.py [output log file path] [output file folder path] [input files]

Usually one also specifies a rule file to execute, and/or rule variations (the loaded ruleset is modified before rule execution of course).  

For each function in the executable section of a rule file, Report Calc (usually) first evaluates each of the function’s parameters, and then it hands them and the function over to Python to evaluate.  When a parameter is evaluated:

* If it is a textual reference to a namespace value, that value is looked up and returned as the parameter’s value.
* If it is a textual or numeric constant or boolean, there is no more work to do.
* If the parameter is an array that begins with a function name, the parameter is itself evaluated as a function, and the result is returned as the parameter’s value.

Report Calc then evaluates the next parameter of the current function, etc.  The interpreter’s performance has not been of concern since it is usually a small fraction of the data-processing profile (assuming no creative uses of the RC system to actually process the data itself).

####Rule modification

In the Galaxy Report Calc interface, a rule modification is accomplished by indicating (using a selection list) the ruleset rule to focus on, which one can optionally remove.  Then one has an input area for appending one or more new rules.  The same functionality is provided on the command line via the “-c” custom code flag.

![Figure X - Modify rule section](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/modify_rule.png)

####Error reporting

The interpreter outputs (in stdio) a log that notes elements of rule execution, and a bit of debugging information for rules that seem to fail silently.  Galaxy provides this via the job execution detail page “stdio” link.

###Workflow engines

A workflow engine is generally pre-programmed to translate an app’s exit code into a pass/fail status, and to respond to this - to ignore, retry, or trigger a general halt to part or all of the workflow.  For example, the Common Workflow Language (CWL), a generalized specification for workflow engine behaviour, defines three possible app outcome message categories: “successCodes”, “temporaryFailCodes”, and “permanentFailCodes” (see [CWL documentation](http://common-workflow-language.github.io/draft-3/#Expressions) ).  All downstream (dependent) processes are on hold until prerequisite app success is marked 100%.

The Galaxy workflow engine v15.10 performs some job and file system state validity checking before a job is submitted, but it doesn’t yet have a facility for automatically retrying a job that fails for any reason (including transient operating system related causes, see galaxy-dev list Vol. 114, Issue 11; This feature is on the Galaxy Trello wish-list). As well, a short-term limitation of the Galaxy user interface workflow editor is that each tool (an encapsulated command line app) must have actual input from one or more other tools in order for it to execute only after the other(s) complete.

![Figure X - Galaxy Workflow incorporation](https://raw.githubusercontent.com/Public-Health-Bioinformatics/rcqc/master/docs/img/qc_workflow.png)

Consequently our demonstration Galaxy pipeline workflow - although it has Report Calc tools placed in optimal nexus points - currently carries on to completion even when a Report Calc tool signals failure and causes itself and the workflow result as a whole to be in an error state.  (The Galaxy workflow engine itself apparently supports indirect app dependencies but only by manually editing the workflow specification file.)  

Note that job halt decisions could be programmed to occur only after a subsequent summary report is assembled simply by having preliminary report apps set some other namespace state variable, e.g. “store(FAIL report/final_status)”.

With respect to Galaxy workflow processing, Report Calc isn’t currently suited to moving appropriate files in place or to connecting other tools dynamically to datasets (e.g. the right reference genome file needs to be in place before execution).  Report Calc’s forte is to control the appropriate parameter details that should be applied to a workflow/pathogen combination.

###Other top-level namespace locations

| Location | Description |
| --- | --- |
| iterator/[call depth] | Provides the dictionary for each current function evaluation (at call depth) for functions that consume iterators. |
| name_index/[variable name] | A dictionary used to lookup namespace locations based on last (z) key of an x/y/z reference path.  If more than one path end in the same variable name, the latest path used in the store() function becomes the lookup. |
| rulesets/[section object] | List of rule sections.  MOVE THIS OUT OF NAMESPACE? |
| rule_index/[location] | Mapping of location key to store() rule (by most recent use).   |
| report_html | This location contains an HTML string that receives links to each output file referenced in a writeFile() command, i.e. each file in the output folder that was generated by Report Calc.  A user defined command can add html contents to this area, for example by adding an html report widget.  |


###Notes:

Used http://www.hostmath.com/ for math expression conversion.
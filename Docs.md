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

    store( statisticN(/contig_lengths 50) report/contigs/N50
    store( statisticN(/contig_lengths 99) report/contigs/N99

*As shown we have not yet addressed options for number formatting of significant digits.*


####Namespace: report/status


####Location abbreviation

####Data file input

####Data file output

####Report daisy-chain

####Rule syntax

####Rule customization

####Built-in math and string functions

####Conditionals and boolean operators

####Regular expressions

####Datatype recognition

####Iteration (looping)


###Interpreter

####Rule modification

####Error reporting


###Workflow engines


###Other top-level namespace locations

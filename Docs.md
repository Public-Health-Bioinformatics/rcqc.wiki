###Index
1. [Design goals](#design-goals)
1. [Installation](#installation)
1. [Rule language](#rule-language)
 1. [Rule sections](#rule-sections)
 1. [Namespace](#namespace)
 1. [Top-level namespaces](#top-level)
 1. [Namespace: report](#namespace-report)
 1. [Namespace: report/status](#namespace-report-status)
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

####Top-level namespaces

####Namespace: report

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

Welcome to the Report Calc for Quality Control (RCQC) wiki!

RCQC is basically an interpreted scripting language that can text-mine documents for field labels and values, and can execute rules that manipulate these values in its memory resident data store in order to control job execution flow within a workflow engine.  It easily provides basic tab-delimited, JSON and HTML reporting of any portion of its data store.

It has been designed to work via both the command line and as a tool within the Galaxy bioinformatics platform.  The design objective has been mainly to offer a basic functional programming language that borrows heavily from python to lessen the learning curve, and which provides elegant text-mining functions so that program code can focus more on expressing the quality control settings and rules involved, for easy inspection and modification.  One can adapt or adjust a workflow without having to hard-code values or recompile code.  RCQC accomplishes loops only through iterators that comb through existing data, and it has no facility for launching other programs, and so is meant to be a "middle-layer" app that can help steer workflow execution.

The documentation covers the RCQC language and a set of recipes for extracting data from a FastQC report, a FLASH log, and a SPAdes assembly contig file.
 
Documentation
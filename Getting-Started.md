##DRAFT
###Installation

This is a regular python 2.6/2.7 script; it has a few dependencies: dateutils and pyparsing, both of which can be installed using pip.  This app also relies on the rcqc_functions/rcqc_functions.py script in its main folder.  

(In the future we may also require rdflib-jsonld to enable JSON-LD encoded ontology metadata to export RDF formatted content). 

###"Hello World"

The first thing to understand is that RCQC's rules interact with a hierarchic namespace of variables and data structures that you set up.  The "report/" namespace is a bit special because it comes already set up with a few fields that indicate the report title, RCQC version, time of generation, and job and quality control status.  You add the rest.  Also, RCQC has for convenience an option that triggers the writing of the "report/" namespace's content directly to an output file in JSON format.

Make a text file called "hello.txt" containing:

    store( "hello world!" report/myvariable)

This instructs the interpreter to store the string "hello world!" into the namespace variable "myvariable" located in path report/myvariable.

Then in the same folder involk the RCQC interpreter:

    rcqc.py ....

You should then see this output JSON in a dataset called "rcqc_json" :
```
{   
    "myvariable": "Hello World!",  
    "date": "2016-02-05 01:42",
    "job": {
        "status": "ok"
    },
    "quality_control": {
        "status": "ok"
    },
    "title": "RCQC Quality Control Report",
    "tool_version": "0.0.7"
}
```
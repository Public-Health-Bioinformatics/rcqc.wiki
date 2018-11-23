## DRAFT
This is a guide to getting started using the command line rcqc.py app.

### Installation

This is a regular python 2.6/2.7 script; it has a few dependencies: dateutils and pyparsing, both of which can be installed using pip.  This app also relies on the rcqc_functions/rcqc_functions.py script in its main folder.  

(In the future we may also require rdflib-jsonld to enable JSON-LD encoded ontology metadata to export RDF formatted content). 

### "Hello World"

The first thing to understand is that RCQC's rules interact with a hierarchic namespace of variables and data structures that you set up.  The "report/" namespace is a bit special because it comes already set up with a few fields that indicate the report title, RCQC version, time of generation, and job and quality control status.  You add the rest.  Also, RCQC has for convenience an option that triggers the writing of the "report/" namespace's content directly to an output file in JSON format.

Make a text file called "hello.txt" containing:

    store( "hello world!" report/myvariable)

This instructs the interpreter to store the string "hello world!" into the namespace variable "myvariable" located in path report/myvariable.

Then in the same folder involk the RCQC interpreter:

    rcqc.py -p hello.txt -o hello.json

You should then see this output JSON in a file called "hello.json" :
```
{   
    "date": "2016-02-05 01:42",
    "job": {
        "status": "ok"
    },
    "quality_control": {
        "status": "ok"
    },
    "title": "RCQC Quality Control Report",
    "tool_version": "0.0.7"
    "myvariable": "Hello World!",  
}
```
Notes about coding variables and constants:
* Minimal whitespace needs to occur between parameters.  Commas are not used as delimiters.
* A parameter is considered numeric if it can be parsed that way - but numbers will be considered strings if quoted.
* Parameters should be quoted if they are strings that contain brackets or spaces that would confuse their interpretation as such.  This is often true of regular expressions.
* Textual parameters like "foo" are looked-up to see if they exist in RCQC's variable namespace.  If they don't exist there then they are interpreted as string constants.  (If there is a conflict - if a string parameter is matched to a stored variable when it should be handled as a constant, just put it in quotes; otherwise one doesn't really need to use quotes.)
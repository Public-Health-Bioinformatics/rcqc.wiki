###Installation

#####Via Galaxy:
The app will be available as the Galaxy RCQC tool in the main http://toolshed.g2.bx.psu.edu .  For now it can be installed via this site's github archive or via http://salk.bccdc.med.ubc.ca/toolshed .

#####Via Command line:
This is a regular python 2.6/2.7 script; it has a few dependencies: dateutils and pyparsing, both of which can be installed using pip.  This app also relies on the rcqc_functions/rcqc_functions.py script in its main folder.  

(In the future we may also require rdflib-jsonld to enable JSON-LD encoded ontology terms to steer conversion into RDF format). 

###"Hello World" using the Galaxy RCQC tool

Running the Galaxy RCQC Tool is an easy way to get started with script writing because one can begin with an empty ruleset, and enter rules in the simple "function(parameter1 parameter2 ...)" syntax in the "Modify Rule Section".  Once you have a line or two, you can run the RCQC tool to see how they execute.  

The first thing to understand is that RCQC's rules interact with a hierarchic namespace of variables and data structures that you set up.  The "report/" namespace is a bit special because it comes already set up with a few fields that indicate the report title, RCQC version, time of generation, and job and quality control status.  You add the rest.  Also, RCQC has for convenience an option that triggers the writing of the "report/" namespace's content directly to an output file in JSON format.

Type this into the "Modify rule section" add rule input area:

    store( "hello world!" report/myvariable)

Then set the "Output 'report/' namespace as json dataset" to "Yes", and submit the form.  You should then see this output JSON in a dataset called "rcqc_json" :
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

####"Hello World" via command line
In this approach, you hand code a JSON file ...
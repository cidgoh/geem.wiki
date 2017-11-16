To convert an OBI compatible OWL ontology into a json data structure that GEEM can process, run the command line:

    > jsonimo.py [path to ontology input OWL file]

(The script may require that you install the python rdflib module). If the input ontology file has import files, the script assumes they are located in an "imports/" folder under the ontology main file. Currently the script outputs a data/ontology/[base name of ontology file].json file. The GEEM portal or the GEEM form renderer only needs this file to display the related web forms and specification formats.

Developers, to see the GEEM portal or form renderer, you will need to access the GEEM index.html page through a webserver. An easy way to do that is to run a minimal python webserver in the same directory:

    > python -m SimpleHTTPServer

Then load the index.html file (usually at the address http://localhost:8000/portal.html ) into a Chrome browser.

Currently, if inappropriate relations between entities exist, circular loops might be possible in rendering form elements. A recursive depth limit of 20 descendant form elements has been instituted for the form rendering. A loop that exceeds this amount is exited, and is reported in the browser's javascript console as an "AWOL loop".
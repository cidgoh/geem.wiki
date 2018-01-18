On the portal.html "Specification" tab, and on the stand-alone form.html "View Specification" menu a choice of specification formats is available for downloading a specification in.

The plain-text tabular format options may be the most accessible for software developers as they spell out the label and definition of each term, as well as synonyms, and numeric and textual field constraints.

* GEEM core nodes .tsv
* GEEM core edges .tsv
* GEEM all nodes .tsv
* GEEM all edges .tsv

The **form** Json (and Yaml) format is a hierarchic data structure whose elements represent form sections and fields, in order.  Hierarchic categorical picklists are represented as ordered dictionaries within dictionaries, recursively.

* GEEM form.json
* GEEM form.yaml

The raw Json (and Yaml) format is in the relatively flat format that is used to drive the GEEM website itself. Each ontology term, including units, gets a top-level entry. The hierarchy of elements in a form are constructed from a given term id, by looking at that term's components and choices (in case of categorical variable fields).

* GEEM raw.json
* GEEM raw.yaml

One last format is called the "GEEM form submission", which offers just one possible way of sending in form generated data. 

In the future we have plans to offer the following formats as further methods for gathering, encoding and managing data, and in the case of OntoFox, of reusing ontology components in another ontology:
            
* Microsoft Excel: This will provide a data entry form according to given specification fields.
* RedCap: The RedCap system holds data specifications and provides data management forms driven by them in tablet and mobile phone friendly formats.  GEEM aims to write a RedCap specification format so that ontology-driven standards can more easily be converted into RedCap forms.
* OntoFox: 


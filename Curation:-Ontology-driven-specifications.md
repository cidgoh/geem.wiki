## GEEM Ontology-driven specifications

GEEM provides a number of annotations and relations for enhancing the display of ontology terms and entities as web forms and specifications.  A GEEM ontology driven specification is located under an OBI "data representational model" class. The minimum set of OBI, RO and other ontology terms are currently provided in a [geem_import.owl](https://raw.githubusercontent.com/GenEpiO/geem/master/geem_import.owl) "starter kit" import file that can be added to an application ontology. It is at the discretion of an ontology curator whether this structure exists within their application ontology directly, or as an import file, or a stand-alone ontology file that draws the necessary parts from the application ontology. In addition units from a unit ontology will need to be imported for any scalar values that require them.

*Note that ontology identifiers given in examples may change if terms are relocated to appropriate ontologies. It is important to include documentation of such term replacement (using for example "replaced by" annotations) in an ontology.*

![GEEM ontology-encoded specifications](https://github.com/GenEpiO/geem/blob/master/docs/images/GEEM_field_design.png)

_Example of a GEEM compatible specification for an NCBI Antibiogram standard data submission which the GenEpiO ontology contains._

At the very least, a standard is composed of one or more categorical or numeric fields of information. A categorical selection may be from a flat list of choices, or from a hierarchic tree of choices. A numeric selection may have a particular numeric data type associated with it, as well it may have a unit (drawn from the Unit Ontology). A standard can also have other standard components as its parts. 

* Each GEEM specification must be a subclass of the OBI data representational model. 
* GenEpiO introduces a "has primitive value spec" object-property relationship for a measurable that indicates what XML xmls:XXXXX data type it is (allowed types are those supported by OWL 2.0, see XSD datatypes section in <https://www.w3.org/TR/rdf-mt/>). Typically one adds an axiom like "'has primitive value spec' some xmls:float" to a measurable datum.
* In Protege, one can place additional constraints on primitive data type content:
Integers can have ranges specified, e.g. "'pH measurement' 'has primitive value spec' some xsd:unsignedByte[>= 0 , <= 14 ]".  Such limits aren't visible to a reasoner, but they are accessible to data entry validation software to work with.
* Strings can have min/max/exact length specified: 'has primitive value spec' max 1 string[maxLength "6"^^string]
* Strings can have regular expression matching. For example an "e-coli K antigen" axiom 'has primitive value spec' some string[pattern "K(1|2a|2ac|3|4|5|6|7|8|9|10|11|12|13|14|15|16|18a|18ab|19|... |101|102|103|X104|X105|X106)"]"
* Categorical selection items can be enhanced with dynamic ontology lookup (of source ontology of selected term id) via a "'UI preferred feature'=lookup" annotation.
* One or more permissible units can be added to a measurable by using the OBI "has measurement unit label" object property, e.g. for "pH measurement" one can state "'has measurement unit label' some pH". Note that currently the 'some' relation must be used for this to work.  The ontology's list of units needs to be prepared as well; Most of GenEpiO's units are supplied by the Units Ontology ([UO](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3468815/)). (In the future we aim to demonstrate unit conversion during data input in GEEM forms).
* Every specification categorical variable (picklist) must be made a member (subclass of) the GenEpiO "categorical tree specification" class. This class has an "'has primitive value spec' some anyURI" which is inherited by its members.
* To indicate that a particular categorical or measurable field is part of a form/report group, use the OBI "*has component*" (RO_0002180) relation to connect the field, e.g. "'line list row record' 'has component' some 'symptom record'".
* One can specify a choice of fields - which are presented in a tabbed interface - in the case where there is more than one way to enter information.  This expression enables a tabbed display and data entry fields for three inputs: "'has component' *some* ('anthropogenic geographic feature' or 'physiographic feature' or biome)" . (Note however that the "some" cardinality is currently the only option allowed, but it is not enforced).

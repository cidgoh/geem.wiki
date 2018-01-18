On the portal.html "Specification" tab, and on the stand-alone form.html "View Specification" menu a choice of specification formats is available for downloading a specification in.

The plain-text tabular format options may be the most accessible for software developers as they spell out the label and definition of each term, as well as synonyms, and numeric and textual field constraints.  Note that this format can mention a particular ontology term more than once - for example the same country list may occur for both billing and shipping parts of a specification.  The tabular format below will list both form fields in full. Note also that the hierarchy of a picklist choice is detailed in its path column.

* GEEM core nodes .tsv : The "core" nodes file contains all field terms in a form, except for the underlying categorical pick-list choices.  
* GEEM core edges .tsv : Links between a parent form element and its underlings are specified here.
* GEEM all nodes .tsv : The "all" nodes file contain all form field terms, including underlying categorical choices.
* GEEM all edges .tsv : As with core edges, but all links that make up categorical hierarchies are included. 

Columns in a "nodes" (ontology term) table:

* **datatype**: one of "model", or one of the XML datatypes allowable under OWL.
* **path**: Forward slash / delimited list of form parts between top level form and given term or component.
* **id**: Ontology_id of term or component
* **uiLabel**: User interface label of term
* **uiDefinition**: User interface definition for term
* **help**: User interface help about term.

The following nodes table fields are used in validating the given field:

* **minValue**: For a numeric variable, minimum value constraint
* **maxValue**: For a numeric variable, maximum value constraint
* **minLength**: For a string variable, minimum string length constraint
* **maxLength**: For a string variable, maximum string length  constraint
* **pattern**: A keyword like "email" that describes a pre-defined string format, or a regular expression constraining a textual or numeric field entry.
* **format**: E.g. "dateFormat:ISO 8601" enables specification of formatting instructions.
* **preferred_unit**: If a field has more than one unit choice, this enables specification of the preferred unit.

Columns in an "edges" table:

* **relation**: Type of relation existing between parent and child, e.g. "component", or "choice"
* **path**: parent term (or component) identifier, including path to that parent.
* **child_id**: child term (or component) identifier.
* **minCardinality**: The minimum number of the child type of entity allowed to exist under parent.
* **maxCardinality**: The maximum number of the child type of entity allowed to exist under parent.

The **form** Json (and Yaml) format is a hierarchic data structure whose elements represent form sections and fields, in order.  Hierarchic categorical picklists are represented as ordered dictionaries within dictionaries, recursively.

* GEEM form.json
* GEEM form.yaml

The **raw** Json (and Yaml) format is in the relatively flat format that is used to drive the GEEM website itself. Each ontology term, including units, gets a top-level entry. The hierarchy of elements in a form are constructed from a given term id, by looking at that term's components and choices (in case of categorical variable fields).

* GEEM raw.json
* GEEM raw.yaml

One last format is called the "GEEM form submission", which shows one of many possible ways of submitting form entries.

In the future we have plans to offer the following formats as further methods for gathering, encoding and managing data, and in the case of OntoFox, of reusing ontology components in another ontology:
            
* Microsoft Excel: This will provide a data entry form according to given specification fields.
* RedCap: The RedCap (http://redcap.vanderbilt.edu) system holds data specifications and provides data management forms driven by them in tablet and mobile phone friendly formats.  GEEM aims to write a RedCap specification format so that ontology-driven standards can more easily be converted into RedCap forms.
* OntoFox: This (http://ontofox.hegroup.org/) system enables generation of an owl file with terms, axioms and annotations directly from given textual term specification file.


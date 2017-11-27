Ontology can be implemented within computing infrastructure to varying degrees. At a minimum, reuse of ontology ids provides disambiguation about the content of a record and offers standards-driven choices; at the other extreme a full ontology representation implementation directly enables federated data querying according to Semantic Web standards. Lesser implementations require extra work to enable ontology-driven querying but may be satisfactory for data exchange.

The approaches below all depend on the reliable mapping of database content to ontology term identifiers available online as Uniform Resource Identifiers ([URIs](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier), see  like "http://purl.obolibrary.org/obo/HP_0012735". Assuming there is no local conflict with another ontology term identifier, the database reference to a term identifier could be abbreviated to its tailing fragment or path element, e.g. "HP_0012735", or with a namespace prefix given, e.g. "obolibrary:HP_0012735".  Note that the [JASON-LD](https://json-ld.org) data format is suited to prefix documentation.

### Tagging or embedding

Ontology terms can be placed directly within words or phrases of text they have been matched to. Such tagged text can be placed directly within database fields, and can be extracted for search indexing or display hyperlinking; some care is required to ensure text expressions don't conflict with the tagging mechanism. 

BioCompute objects (https://hive.biochemistry.gwu.edu/htscsrs/biocompute)  illustrate this, e.g. https://hive.biochemistry.gwu.edu/tst/biocompute/view/1298/)

    {
    "object_id": 1298, 
    "type_id": 381, 
    "name": "Identification of recombinant antihemophilic factor VII [UniProt:P00451] inhibitor SNPs [SO:0000694] in human [taxID:9606] blood [UBERON:0000178] extracted from patients with hemophilia A [DOID:12134]", 
    "title": "Identification of recombinant antihemophilic factor", 
    "version": "1.0", 
    ... 

### Lookup tables

A database field that holds controlled vocabulary items may be provided with a lookup table of values - names of countries, disease symptoms etc. These lists can be restructured to use key-value pairs instead, where an ontology identifier is a key for each textual value. (Lookup tables may already have numeric keys which can be converted to ontology URI's.)

This can be enhanced for multilingual access by including a language type column. Lookup tables can even be driven by  online ontology multilingual label and definition content obtained from sources like [OLS](https://www.ebi.ac.uk/ols/index).

#### Example database transformation

table_symptom

| patient id | symptom | date |
| ---------- | ------- | ---- |  
| 123	     |  cough  | 2017/11/20 |

table_symptom_lookup (used in data entry menus)

| label |
| ----- |
| cough |
| fever |
| headache |
 
*becomes ...*

table_symptom

| patient id | symptom  | date |
| ---------- | -------- | ---- |
| 123	| HP_0012735	| 2017/11/20 |

table_symptom_lookup

| id	| label |
| ----- | ----- |
| HP_0012735	| cough |
| HP_0001945	| fever |
| HP_0002315	| headache |

(If convenient, consider merge all term lookup terms into a single "table_lookup" with id, label, and list name columns.)


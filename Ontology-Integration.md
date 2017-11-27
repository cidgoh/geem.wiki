Ontology can be implemented within computing infrastructure to varying degrees. At a minimum, reuse of ontology ids provides disambiguation about the content of a record and offers standards-driven choices; at the other extreme a full ontology representation implementation directly enables federated data querying according to Semantic Web standards. Lesser implementations require extra work to enable ontology-driven querying but may be satisfactory for data exchange.

The approaches below all depend on the reliable mapping of database content to ontology term identifiers available online as Uniform Resource Identifiers ([URIs](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier), see  like "http://purl.obolibrary.org/obo/HP_0012735". Assuming there is no local conflict with another ontology term identifier, the database reference to a term identifier could be abbreviated to its tailing fragment or path element, e.g. "HP_0012735", or with a namespace prefix given, e.g. "obolibrary:HP_0012735".  Note that the [JASON-LD](https://json-ld.org) data format is suited to prefix documentation.

### Tagging or embedding

Ontology terms can be placed directly within words or phrases of text they have been matched to. Such tagged text can be placed directly within database fields, and can be extracted for search indexing or display hyperlinking; some care is required to ensure text expressions don't conflict with the tagging mechanism. 

`BioCompute objects (https://hive.biochemistry.gwu.edu/htscsrs/biocompute)  illustrate this, e.g. https://hive.biochemistry.gwu.edu/tst/biocompute/view/1298/)

{
    "object_id": 1298, 
    "type_id": 381, 
    "name": "Identification of recombinant antihemophilic factor VII [UniProt:P00451] inhibitor SNPs [SO:0000694] in human [taxID:9606] blood [UBERON:0000178] extracted from patients with hemophilia A [DOID:12134]", 
    "title": "Identification of recombinant antihemophilic factor", 
    "version": "1.0", 
...`
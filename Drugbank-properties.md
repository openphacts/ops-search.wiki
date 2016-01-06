## Properties of drugbank:Drug

SPARQL query:

```sparql
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX drugbank: <http://bio2rdf.org/drugbank_vocabulary:>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX obohash: <http://purl.obolibrary.org/obo#>
PREFIX cheminf: <http://semanticscience.org/resource/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX uniprot: <http://purl.uniprot.org/core/>
PREFIX oboslash: <http://purl.obolibrary.org/obo/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX chembl: <http://rdf.ebi.ac.uk/terms/chembl#>
SELECT DISTINCT ?property
WHERE {
 GRAPH <http://www.openphacts.org/bio2rdf/drugbank> {
   ?id a drugbank:Drug ;
       ?property ?anything .
 }
}
```

* http://www.w3.org/1999/02/22-rdf-syntax-ns#type
* http://www.w3.org/2000/01/rdf-schema#label
* http://www.w3.org/2000/01/rdf-schema#seeAlso
* http://www.w3.org/2002/07/owl#sameAs
* http://rdfs.org/ns/void#inDataset
* http://purl.org/dc/terms/description
* http://purl.org/dc/terms/identifier
* http://purl.org/dc/terms/title
* http://bio2rdf.org/bio2rdf_vocabulary:identifier
* http://bio2rdf.org/bio2rdf_vocabulary:namespace
* http://bio2rdf.org/bio2rdf_vocabulary:uri
* http://bio2rdf.org/bio2rdf_vocabulary:x-identifiers.org
* http://bio2rdf.org/drugbank_vocabulary:absorption
* http://bio2rdf.org/drugbank_vocabulary:affected-organism
* http://bio2rdf.org/drugbank_vocabulary:brand
* http://bio2rdf.org/drugbank_vocabulary:calculated-properties
* http://bio2rdf.org/drugbank_vocabulary:carrier
* http://bio2rdf.org/drugbank_vocabulary:category
* http://bio2rdf.org/drugbank_vocabulary:clearance
* http://bio2rdf.org/drugbank_vocabulary:ddi-interactor-in
* http://bio2rdf.org/drugbank_vocabulary:dosage
* http://bio2rdf.org/drugbank_vocabulary:drug-classification-category
* http://bio2rdf.org/drugbank_vocabulary:drug-group
* http://bio2rdf.org/drugbank_vocabulary:drugbank-id
* http://bio2rdf.org/drugbank_vocabulary:enzyme
* http://bio2rdf.org/drugbank_vocabulary:experimental-properties
* http://bio2rdf.org/drugbank_vocabulary:food-interaction
* http://bio2rdf.org/drugbank_vocabulary:half-life
* http://bio2rdf.org/drugbank_vocabulary:indication
* http://bio2rdf.org/drugbank_vocabulary:manufacturer
* http://bio2rdf.org/drugbank_vocabulary:mechanism-of-action
* http://bio2rdf.org/drugbank_vocabulary:metabolism
* http://bio2rdf.org/drugbank_vocabulary:mixture
* http://bio2rdf.org/drugbank_vocabulary:packager
* http://bio2rdf.org/drugbank_vocabulary:patent
* http://bio2rdf.org/drugbank_vocabulary:product
* http://bio2rdf.org/drugbank_vocabulary:protein-binding
* http://bio2rdf.org/drugbank_vocabulary:route-of-elimination
* http://bio2rdf.org/drugbank_vocabulary:salt
* http://bio2rdf.org/drugbank_vocabulary:synonym
* http://bio2rdf.org/drugbank_vocabulary:target
* http://bio2rdf.org/drugbank_vocabulary:toxicity
* http://bio2rdf.org/drugbank_vocabulary:transporter
* http://bio2rdf.org/drugbank_vocabulary:volume-of-distribution
* http://bio2rdf.org/drugbank_vocabulary:x-ahfs
* http://bio2rdf.org/drugbank_vocabulary:x-atc
* http://bio2rdf.org/drugbank_vocabulary:x-bindingdb
* http://bio2rdf.org/drugbank_vocabulary:x-cas
* http://bio2rdf.org/drugbank_vocabulary:x-chebi
* http://bio2rdf.org/drugbank_vocabulary:x-chemspider
* http://bio2rdf.org/drugbank_vocabulary:x-dpd
* http://bio2rdf.org/drugbank_vocabulary:x-gtp
* http://bio2rdf.org/drugbank_vocabulary:x-iuphar
* http://bio2rdf.org/drugbank_vocabulary:x-kegg
* http://bio2rdf.org/drugbank_vocabulary:x-ndc
* http://bio2rdf.org/drugbank_vocabulary:x-pdb
* http://bio2rdf.org/drugbank_vocabulary:x-pharmgkb
* http://bio2rdf.org/drugbank_vocabulary:x-pubchemcompound
* http://bio2rdf.org/drugbank_vocabulary:x-pubchemsubstance
* http://bio2rdf.org/drugbank_vocabulary:x-wikipedia
* http://bio2rdf.org/drugbank_vocabulary:x-uniprot
* http://bio2rdf.org/drugbank_vocabulary:x-genbank
 
## Properties of drugbank:Target

```sparql
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX drugbank: <http://bio2rdf.org/drugbank_vocabulary:>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX obohash: <http://purl.obolibrary.org/obo#>
PREFIX cheminf: <http://semanticscience.org/resource/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX uniprot: <http://purl.uniprot.org/core/>
PREFIX oboslash: <http://purl.obolibrary.org/obo/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX chembl: <http://rdf.ebi.ac.uk/terms/chembl#>
SELECT DISTINCT ?property
WHERE {
 GRAPH <http://www.openphacts.org/bio2rdf/drugbank> {
   ?id a drugbank:Target ;
       ?property ?anything .
 }
}
```

* http://www.w3.org/1999/02/22-rdf-syntax-ns#type
* http://www.w3.org/2000/01/rdf-schema#label
* http://rdfs.org/ns/void#inDataset
* http://purl.org/dc/terms/identifier
* http://purl.org/dc/terms/title
* http://bio2rdf.org/bio2rdf_vocabulary:identifier
* http://bio2rdf.org/bio2rdf_vocabulary:namespace
* http://bio2rdf.org/bio2rdf_vocabulary:uri
* http://bio2rdf.org/bio2rdf_vocabulary:x-identifiers.org
* http://bio2rdf.org/drugbank_vocabulary:cellular-location
* http://bio2rdf.org/drugbank_vocabulary:gene-name
* http://bio2rdf.org/drugbank_vocabulary:general-function
* http://bio2rdf.org/drugbank_vocabulary:go-component
* http://bio2rdf.org/drugbank_vocabulary:go-function
* http://bio2rdf.org/drugbank_vocabulary:go-process
* http://bio2rdf.org/drugbank_vocabulary:id
* http://bio2rdf.org/drugbank_vocabulary:locus
* http://bio2rdf.org/drugbank_vocabulary:molecular-weight
* http://bio2rdf.org/drugbank_vocabulary:name
* http://bio2rdf.org/drugbank_vocabulary:organism
* http://bio2rdf.org/drugbank_vocabulary:specific-function
* http://bio2rdf.org/drugbank_vocabulary:synonym
* http://bio2rdf.org/drugbank_vocabulary:theoretical-pi
* http://bio2rdf.org/drugbank_vocabulary:transmembrane-regions
* http://bio2rdf.org/drugbank_vocabulary:x-genatlas
* http://bio2rdf.org/drugbank_vocabulary:x-genbank
* http://bio2rdf.org/drugbank_vocabulary:x-genecards
* http://bio2rdf.org/drugbank_vocabulary:x-gi
* http://bio2rdf.org/drugbank_vocabulary:x-gtp
* http://bio2rdf.org/drugbank_vocabulary:x-hgnc
* http://bio2rdf.org/drugbank_vocabulary:x-iuphar
* http://bio2rdf.org/drugbank_vocabulary:x-pfam
* http://bio2rdf.org/drugbank_vocabulary:x-taxonomy
* http://bio2rdf.org/drugbank_vocabulary:x-uniprot
* http://bio2rdf.org/drugbank_vocabulary:induction-strength
* http://bio2rdf.org/drugbank_vocabulary:inhibition-strength
 
## Properties of drugbank:Enzyme

```sparql
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX drugbank: <http://bio2rdf.org/drugbank_vocabulary:>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX obohash: <http://purl.obolibrary.org/obo#>
PREFIX cheminf: <http://semanticscience.org/resource/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX uniprot: <http://purl.uniprot.org/core/>
PREFIX oboslash: <http://purl.obolibrary.org/obo/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX chembl: <http://rdf.ebi.ac.uk/terms/chembl#>
SELECT DISTINCT ?property
WHERE {
 GRAPH <http://www.openphacts.org/bio2rdf/drugbank> {
   ?id a drugbank:Enzyme ;
       ?property ?anything .
 }
}
```

* http://www.w3.org/1999/02/22-rdf-syntax-ns#type
* http://www.w3.org/2000/01/rdf-schema#label
* http://rdfs.org/ns/void#inDataset
* http://purl.org/dc/terms/identifier
* http://purl.org/dc/terms/title
* http://bio2rdf.org/bio2rdf_vocabulary:identifier
* http://bio2rdf.org/bio2rdf_vocabulary:namespace
* http://bio2rdf.org/bio2rdf_vocabulary:uri
* http://bio2rdf.org/bio2rdf_vocabulary:x-identifiers.org
* http://bio2rdf.org/drugbank_vocabulary:cellular-location
* http://bio2rdf.org/drugbank_vocabulary:gene-name
* http://bio2rdf.org/drugbank_vocabulary:general-function
* http://bio2rdf.org/drugbank_vocabulary:go-function
* http://bio2rdf.org/drugbank_vocabulary:go-process
* http://bio2rdf.org/drugbank_vocabulary:id
* http://bio2rdf.org/drugbank_vocabulary:induction-strength
* http://bio2rdf.org/drugbank_vocabulary:inhibition-strength
* http://bio2rdf.org/drugbank_vocabulary:locus
* http://bio2rdf.org/drugbank_vocabulary:molecular-weight
* http://bio2rdf.org/drugbank_vocabulary:name
* http://bio2rdf.org/drugbank_vocabulary:organism
* http://bio2rdf.org/drugbank_vocabulary:specific-function
* http://bio2rdf.org/drugbank_vocabulary:synonym
* http://bio2rdf.org/drugbank_vocabulary:theoretical-pi
* http://bio2rdf.org/drugbank_vocabulary:transmembrane-regions
* http://bio2rdf.org/drugbank_vocabulary:x-genatlas
* http://bio2rdf.org/drugbank_vocabulary:x-genbank
* http://bio2rdf.org/drugbank_vocabulary:x-genecards
* http://bio2rdf.org/drugbank_vocabulary:x-gi
* http://bio2rdf.org/drugbank_vocabulary:x-hgnc
* http://bio2rdf.org/drugbank_vocabulary:x-pfam
* http://bio2rdf.org/drugbank_vocabulary:x-taxonomy
* http://bio2rdf.org/drugbank_vocabulary:x-uniprot
* http://bio2rdf.org/drugbank_vocabulary:go-component
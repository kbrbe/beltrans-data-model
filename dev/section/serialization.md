
## Corpus Serialization

During the project we used several [=named-graphs=] to store the data.
However, this makes SPARQL queries more complex and hence we also provide
a serialization in a single graph for easier accessibility.

### Multi-graph serialization
During the project we used several [=named-graphs=] to store the data.
i.e. statements about a resource <x> in one graph, but additional statements in other graphs.
This allowed us to perform update operations on particular subsets of the statements.

We used the following named graphs to store (generated) RDF per data source.

* `http://master-data`
* `http://isni-sru`
* `http://kbr-syracuse`
* `http://kbr-linked-authorities`
* `http://kbr-originals`
* `http://bnf-originals`
* `http://bnf-publications`
* `http://kb-publications`
* `http://kb-linked-authorities`
* `http://kb-originals`
* `http://unesco`

The following named graphs contain the integrated data, i.e. the BELTRANS database with dedicated records, referring to source records in the respective data source named graphs.

* `http://beltrans-manifestations`
* `http://beltrans-contributors`
* `http://beltrans-geo`
* `http://beltrans-originals`
* `http://beltrans-works`

For example, based on properties with textual location information such as `ex:book schema:locationCreated "Brussel"`, stored in one named graph,
we had a Python script that created structured referenced data which we stored in another named graph, e.g. `ex:book schema:locationCreated ex:brussel . ex:brussel rdf:type schema:Place ; rdfs:label "Brussel" .`.
In a SPARQL query one can indicate which `schema:locationCreated` you are interested in by specifying one of the named graphs.


## Single-graph serialization

The consolidated corpus data are available in a single graph.
This required a data migration from the more-rich multi-graph setup to a single graph
in a semantically sound way.
For example, querying `schema:locationCreated` values from our corpus in a single graph
would result in literal values such as "Brussels" as well as instances of `schema:Place`
if we simply would copy everything over.
Hence we have to make sure that we get uniform query results by for example using different properties
or decide to only migrate one of the representations, in this example this is either the literal or the object.


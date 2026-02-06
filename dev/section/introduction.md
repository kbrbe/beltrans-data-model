## Introduction

The project _Intra-Belgian literary translations since 1970 (BELTRANS)_ studies the untold history of literary translation flows in Belgium between French and Dutch in the period 1970-2020.

As part of the research activities, a corpus of bibliographic and authority metadata was created based on various data sources.
For semantic interoperability we used the Resource Description Framework (RDF) to integrate the data.

In essence, we use concepts of the W3C Provenance Ontology (PROV-O) as basis
and reuse as much as possible RDF terms from the common schema.org vocabulary
and other more specialized vocabularies such as from the Bibframe ontology.
Where necessary we defined our own terms.

This document specifies the used RDF terms and provides examples around the different key concepts

* Translations
* Contributors
* Locations
* Originals
* Works

as well as how these terms were serialized in one or more RDF [=named-graphs=].

<section id="conformance">
Conformance requirements are expressed with a combination of descriptive assertions and [[RFC2119]] terminology. 

<p id="respecRFC2119">The key words 
  <em class="rfc2119">MAY</em>, 
  <em class="rfc2119">MUST</em>, 
  <em class="rfc2119">MUST NOT</em>, 
  <em class="rfc2119">REQUIRED</em>, 
  <em class="rfc2119">SHALL</em>, 
  <em class="rfc2119">SHALL NOT</em>, 
  <em class="rfc2119">SHOULD</em>, 
  <em class="rfc2119">SHOULD NOT</em>, 
  <em class="rfc2119">RECOMMENDED</em>, 
  <em class="rfc2119">MAY</em>,
  and <em class="rfc2119">OPTIONAL</em>, 
  in the normative parts of this document are to be interpreted as described in RFC 2119.
</p>

</section>

## Open World Assumption

This data model follows the Open World Assumption ([=OWA=]), common in the web and Linked Open Data, hence a missing property does not mean that it does not exist,
just that it is not known.
For example, in cases where we do not know what the year of publication for a book is, we do not indicate "unknown" or something similar, we rather do not mention the property at all.



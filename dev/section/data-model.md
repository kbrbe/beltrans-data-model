## Data model

This sections provides an overview of a translation and furthermore focuses on the following different aspects and links to other concepts:
activities, contributors, originals and locations.

### Overview

The following figure provides an overview of the different concepts and how they relate to each other.
In the remainder of the section we briefly discuss the underlying structure
and in the next section we zoom into the different aspects of the data model.

* todo: general picture, eventually with different colors, and each colors is then further specified in another section

#### PROV-O model

Terms from the PROV ontology, PROV-O (based on the PROV data model (PROV-DM)) are used or extended, but moreover the general principles of PROV are applied in the BELTRANS data model:
namely that we have `agents`, `activities` and `entities`.

##### Agents

A [=PROV agent=] is the overall concept that we use for actors.
Concretely we use the following two classes of schema.org to indicate such agents:

* `schema:Person`
* `schema:Organization`

##### Activities

We use the following [=PROV activities=] that are subclasses we defined on `prov:Activity`.

* `btm:TranslationActivity`, to be able to specify the creation of a translation based on an original and the related contributor roles.
* `btm:CorrelationActivity`: Within BELTRANS data from different sources are integrated by common identifiers (e.g. two book records based on common ISBN). 
However, whenever there was no common identifier or where we could not alter one of the data sources, 
we used [=correlation lists=]. We use this class to indicate that certain entities in our data come from such a manually curated spreadsheet.
* `btm:CorrelationRemovalActivity`: Similar to the explanation above, but such activities are used to indicate which manual curated entities should be removed.

##### Entities

We use the following [=PROV entities=]:

* Translations
* Originals
* Works

The following sections specify which concrete classes we use to indicate such entities.

#### Web annotations

We sometimes have to make statements about something based on a certain motivation.
For this we make use of the W3C Web Annotations standard.



### Translations

One of the key concepts of the corpus are [=Translations=]. 
In the following we describe different properties and provide examples.

**Types of translations**
We reuse the generic class `schema:CreativeWork` to declare translations.
Furthermore we use the following self-created classes to further describe
specific subsets of translations.

<p class="note" title="">
Initially we used the property `schema:isPartOf` to denote specific subsets,
for example `ex:book schema:isPartOf btid:beltransCorpus`.
However, applications such as SAMPO-UI require to classes to specify
what is shown in a user interface perspective.
</p>

* `btm:BeltransTranslation` (`schema:isPartOf btid:beltransCorpus`)
  * Instances of this class are translations between Dutch or French, published between 1970-2020 and from which at least one contributor is of Belgian nationality. (see [=nationality filter=] for more details.
* `btm:BeltransGenreTranslation` (`schema:isPartOf btid:beltransGenre`)
  * Instances of this class are translations that are assigned one of the [=beltrans genres=].
* `btm:MultilingualManifestation`

One can use a combination of these classes to query different subsets.
For example all translations of BELTRANS genre that also pass the nationality filter (instances of `btm:BeltransTranslation` AND `btm:BeltransGenreTranslation`.

The main difference is that in the project we mainly focused on instances of `btm:BeltransTranslation` with special attention to instances of `btm:BeltransGenreTranslation`.
This means that instances of those classes did undergo more manual refinements.

**Identifiers of translations**
Each translation has a unique [=UUID=] identifier. 
As we integrated data from different data sources, a translation may have more local identifiers.
Additionally books are usually identified by the International Standard Book Number (ISBN),
either in its old variant, the 10 digit ISBN-10 or the modern 13 digit ISBN-13.
The unique BELTRANS ID is indicated with the property `dcterms:identifier`.
Other identifiers are indicated by using the BIBFRAME ontology.

<pre class="example">
<pre class="turtle">

#
# A book linking to different instances of bf:Identifier
# as well as a direct link to an ISBN-10
#
ex:book a schema:CreativeWork ;
        dcterms:identifier "ea8c2233-8694-4e13-998a-c3592eddad5f" ;
        bibo:isbn10 "..." ;
        bf:identifiedBy ex:bookKBR ;
        bf:identifiedBy ex:bookKB ;
        bf:identifiedBy ex:bookBnF ;
        bf:identifiedBy ex:bookUnesco ;
        bf:identifiedBy ex:bookISBN10 .

ex:bookKBR a bf:Identifier ;
           rdfs:label "KBR" ;
           rdf:value "..." .

ex:bookBnF a bf:Identifier ;
           rdfs:label "BnF" ; 
           rdf:value "..." .

ex:bookUnesco a bf:Identifier ;
              rdfs:label "Unesco" ;
              rdf:value "..." .

ex:bookISBN10 a bf:Identifier ;
              rdfs:label "ISBN-10" ;
              rdf:value "..." .
</pre>
</pre>

<p class="note" title="">
The BIBFRAME ontology also has specific subclasses of bf:Identifier, such as bf:Isni which then does not require a dedicated rdfs:label (as the name is implied by the specific class).
However, not all identifiers have a specific subclass and because we want a generic
SPARQL query to obtain all identifiers and their name we always indicate the generic class bf:Identifier
as well as the related `rdfs:label` and `rdf:value`.
</p>


#### Genre of translations
We indicate one or more genres of translations with the property `schema:about`
and a URI that represents a genre of the [=Belgian Bibliography=].
The URIs are build based on the internal KBR LEXICON code.
For example `LEXICON_000000090` for `850 Comics.`.

#### Creation of translations
In our PROV-O based data model, translations are the result of a translation activity.

Todo

#### Links to contributors
A translation links to [=contributors=] in a redundant way.

* Direct links between translations and contributors
are made with RDF properties based on MARC relator codes.
* Direct links via schema.org properties exist
for a small subset of roles, namely `schema:author`, `schema:translator` and `schema:publisher`.
* PROV-O annotations in the form of `prov:Association` instances with the property `prov:hadRole` and the related translation activity.

<p class="note" title="">
Currently all three ways of indicating contributors are explicitly part of the RDF data.
These annotations were created with a single [=RML=] mapping file.
Another option would be to only indicate the role using the third technique
and derive the first two automatically via SPARQL INSERT queries or, on query time, with reasoning rules.
</p>


<pre class="example">
<pre class="turtle">

#
# Definition of a translation with direct links to contributor with role-specific attributes
#
ex:book a schema:CreativeWork ;
        prov:wasGeneratedBy ex:bookTranslationActivity ;
        schema:author ex:person1 ;
        marcrel:aut ex:person1 ;
        marcrel:ill ex:person2 .

#
# The translation activity linking to one association per contributor
#
ex:bookTranslationActivity a prov:Activity ;
                           prov:generated ex:book ;
                           prov:qualifiedAssociation ex:bookPerson1Assoc ;
                           prov:qualifiedAssociation ex:bookPerson2Assoc .

#
# Associations indicating in which role a contributor contributed to an activity
#
ex:bookPerson1Assoc a prov:Association ;
                    prov:hadRole btid:role_aut ;
                    prov:activity ex:bookTranslationActivity .

ex:bookPerson2Assoc a prov:Association ;
                    prov:hadRole btid:role_ill ;
                    prov:activity ex:bookTranslationActivity .
</pre>
</pre>                          


#### Links to locations
Location information is either stored as [=literal values=] or after an enrichment step by using URL entities.


#### ??

* btm:sourceLanguage

#### Other literal values of translations

A translation has the following literal properties that we did not yet discuss in detail:

* `schema:name`
* `schema:datePublished`
* `bibo:isbn10`
* `bibo:isbn13`
* `rdfs:comment`
* `rdfs:label`


### Contributors

Persons and Organizations

Mention the different roles and how roles are assigned based on specific properties or via general prov:role association

* `btm:hasNameVariant`
* `btm:hasPseudonym`
* `btm:isPseudonymOf`

### Location
How geo information is encoded

* `btm:isoCode`
* `btm:matchCandidate`

### Originals

### Works



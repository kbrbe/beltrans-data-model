## Terminology

Throughout the document, the following terminology is used (sorted alphabetically).

<dl>

  <dt><dfn id="dfn-belgian-bibliography">Belgian Bibliography</dfn></dt>
  <dd>
    The Belgian Bibliography exists since 1875 and published online since 1998.
    It consists of all publications published in Belgium or publications by Belgian authors who are domiciled in Belgium published abroad.
    The bibliography currenclty consists of ten main categories like `200 Theology. Religions.`
    or `800 Literature. History and literary criticism`.
  </dd>

  <dt><dfn id="dfn-beltrans-genres">BELTRANS genres</dfn></dt>
  <dd>
    These genres from the [=Belgian Bibliography=] are the main focus of the BELTRANS PhD students.
    Genres with the following prefix are included: 81, 83, 84, 85, 86, 900, 92, 93, 95, 96, 97. 
    Thus for instance `810 Poetry.` or `850 Comics.`.
  </dd>

  <dt><dfn id="dfn-correlation-list">Correlation list</dfn></dt>
  <dd>
    A spreadsheet in which a human validator specifies one entity per row
    and indicates local identifiers of this entity in different columns.
    I.e. the human validator correlates the different local records by aligning their identifiers in a single row.
  </dd>


  <dt><dfn id="dfn-contributor">Contributor</dfn></dt>
  <dd>
    A person or organization that contributed to the creation of a [=translation=] or an [=original=].
    We use MARC relator codes to indicate the role that a contributor had in the creation.
    See also [=nationality filter=] that was performed with the help of assigned roles.
  </dd>




  <dt><dfn id="dfn-in-house-translation">In-house translation</dfn></dt>
  <dd>
    A specific type of [=Translation=] that was created by an often unknown [=Translator=] internal to the publishing process
    (e.g. an employee of an organizational [=Publisher=]).
  </dd>

  <dt><dfn id="dfn-literal-value">Literal value</dfn></dt>
  <dd>
    According to the definition in the RDF standard, a literal is used for values such as strings, numbers and dates. It is thus not a URI. Examples are "Brussels", "42" or "2024-01-01".
    It can be a language-tagged string like `"Brussels"@en` or `"Bruxelles"@fr` or
    be described with a data type like `"2024-01-01"^^xsd:date`
  </dd>



  <dt><dfn id="dfn-named-graph">Named-Graph</dfn></dt>
  <dd>
    The context URI of an [=RDF triple=], i.e. a fourth component which makes an RDF triple an [=RDF quad=].
    Among others, this allows to select several RDF triples with the same context URI, thus "within the same named graph".
  </dd>

  <dt><dfn id="dfn-nationality-filter">Nationality filter</dfn></dt>
  <dd>
    Within BELTRANS we are interested in translations where Belgian's were involved.
    The nationality filter applies if [=contributors=] of one of the following MARC roles
    are identified to be Belgians (the MARC code is provided in brackets):
    authors (aut), scenarists (sce), illustrators (ill) or publishing directors (pbd)
  </dd>




  <dt><dfn id="dfn-original">Original</dfn></dt>
  <dd>
    A book that was published by a [=Publisher=] in a specific [=Source Language=] and that was not published before in other languages.
  </dd>

  <dt><dfn id="dfn-prov-agent">PROV agent</dfn></dt>
  <dd>    
    According to PROV-DM, an agent is something that bears some form of responsibility for an activity taking place, for the existence of an entity, o rfor another agent's activity.
  </dd>

  <dt><dfn id="dfn-prov-activity">PROV activity</dfn></dt>
  <dd>    
    According to PROV-DM, an activity is something that occurs over a period of time and acts upon or with entities; it may include consuming, processing, transforming, modifying, relocating, using, or generating entities.
  </dd>

  <dt><dfn id="dfn-prov-entity">PROV entity</dfn></dt>
  <dd>    
    According to PROV-DM, an entity is a physical, digital, conceptual, or other kind of thing with some fixed aspects; entities may be real or imaginary.
  </dd>






  <dt><dfn id="dfn-publisher">Publisher</dfn></dt>
  <dd>
    An organization or an individual that makes information or other forms of creative works available to the public for sale or free of charge,
    i.e. an organization or an individual that publishes information or other forms of creative works.
  </dd>

  <dt><dfn id="dfn-rdf-triple">RDF Triple</dfn></dt>
  <dd>
    A statement with a subject, predicate and object, where the subject and predicate are Uniform Resource Identifiers (URIs) and the object can be a URI or a [=Literal value=].
    See ...
  </dd>

  <dt><dfn id="dfn-rdf-quad">RDF Quad</dfn></dt>
  <dd>
    A statement with a context, subject, predicate and object, where the context, subject and predicate are Uniform Resource Identifiers (URIs) and the object can be a URI or a [=Literal value=].
    In the following example, the definition of two books is in the named graph `ex:kbr`, whereas additional location information is in the named graph `ex:geo`.
    <pre class="turtle">
      ex:book1 a schema:CreativeWork ex:kbr .
      ex:book2 a schema:CreativeWork ex:kbr .
      ex:book1 schema:locationCreated ex:brussels ex:geo .
      ex:brussels a schema:Place ex:geo . 
    </pre>
  </dd>



  <dt><dfn id="dfn-rml">RML</dfn></dt>
  <dd>
    The RDF Mapping Language (RML) is a mapping language defined to express customized mapping rules from heterogeneous data structures and serializations to the RDF data model.
  </dd>




  <dt><dfn id="dfn-source-language">Source Language</dfn></dt>
  <dd>
    The language a book was originally published in, i.e. the language of an [=Original=].
  </dd>

  <dt><dfn id="dfn-target-language">Target Language</dfn></dt>
  <dd>
    The language of a published book that was translated by a [=Translator=] from a [=Source Language=], i.e. the language of a [=Translation=].
  </dd>

  <dt><dfn id="dfn-translation">Translation</dfn></dt>
  <dd>
    A book that was published by a [=Publisher=] and that is the result of a translation activity,
    i.e. a known/unknown [=Translator=] was responsible to translate the [=Original=] book from a [=Source Language=] to a [=Target Language=].
  </dd>

  <dt><dfn id="dfn-translator">Translator</dfn></dt>
  <dd>
    Someone who translates a (published) book from a [=Source Language=] to a [=Target Language=], usually a person.
    This person might be known or unknown, the latter is often the case for [=In-house translations=] where no translator is indicated in the published book or the book metadata.
  </dd>

  <dt><dfn id="dfn-uuid">UUID</dfn></dt>
  <dd>
    A Universally Unique Identifier (UUID) is a number of 32 hexadecimal digits that is basically unique.
    An example is `ea8c2233-8694-4e13-998a-c3592eddad5f`. The first block consists of random digits, the second block is based on the timestamp,
    the third block starts with 4, indicating that this is a UUID of version 4, the fourth block are clock sequence bits, and the last block is random again (as this is version 4, in other versions the last block is based on the MAC address of the machine that generated the UUID).
  </dd>





  <dt><dfn id="dfn-alternate-name">alternate name</dfn></dt>
  <dd>
    [=Authorities=] (such as persons or organizations) may have several spellings.
    Next to the [=preferred-name=] spelling, alternate names record other possible spellings.
    This makes them useful for Information Retrieval.
  </dd>

  <dt><dfn id="dfn-authority">authority</dfn></dt>
  <dd>
    This term from Information science, often used in the library domain, specifies a record within a controlled vocabulary.
    Specifically it covers "authorized forms of names, subjects and subject subdivisions" [[MARC21Aut]].
    Historically used as a uniform way to spell something and hence a form of identifier.
  </dd>

  <dt><dfn id="dfn-data-minimization">data minimization</dfn></dt>
  <dd>
    This is a global principle about processing only the necessary amount of personal data.
    Within Europe it is a fundamental privacy principle as part of the General Data Protection Regulation ([[GDPR]]).
  </dd>

  <dt><dfn id="dfn-data-subject">data-subject</dfn></dt>
  <dd>
    According to the GDPR: ...
  </dd>

  <dt><dfn id="dfn-entity">entity</dfn></dt>
  <dd>
    Todo: definition of an entity
  </dd>

  <dt><dfn id="dfn-isni">ISNI</dfn></dt>
  <dd>
    The International Standard Name Identifier (ISO 27729) is used to uniquely identify persons and organisations involved in the creation, production, management and distribution of cultural content. ISNI is a unique and permanent 16-digit number. KBR, the main coordinating partner of MetaBelgica is ISNI registration agency and is empowered to assign new ISNI identifiers.
  </dd>

  <dt><dfn id="dfn-owa">OWA</dfn></dt>
  <dd>
    The Open World Assumption (OWA) specifies that ...
  </dd>

  <dt><dfn id="dfn-property">property</dfn></dt>
  <dd>
    Todo: definition of a property
  </dd>

  <dt><dfn id="dfn-property-instance">property instance</dfn></dt>
  <dd>
    The usage of a property on an entity, i.e. the value of the property. If John is a person entity, Ghent a city entity and place of birth a property. Then the statement that John was born in Ghent is the property instance.
  </dd>



  <dt><dfn id="dfn-preferred-name">preferred-name</dfn></dt>
  <dd>
    [=Authorities=] (such as persons or organizations) may have several spellings.
    Next to zero or more [=alternate names=], preferred-names are the historically uniform way to denote the name in [=authority=] control.
    For modern web-based systems, a single preferred name (per language) can also serve as "the" label of a record.
  </dd>




</dl>

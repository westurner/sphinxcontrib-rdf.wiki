==========
Roadmap
==========

.. contents::

Objectives
------------
| name: Objectives
| @type:Completeable:

- Extend docutils and/or sphinx (w/ roles and directives)
- Extend docutils if justified
- Static RDFa in RST
- JSON-LD in RST
- YAML-LD in RST
- Hook to do validation of structured data

Plan:

- rdf directive
- rdfa


RDF Directive
--------------
- Docutils/sphinx directive to include RDF in RST for sphinx HTML
- Display modes: [(both (raw, show (default template)), templatepath.j2
- Syntax highlight raw
- and/or formatted w/ template
- Generate files on disk from data in documents
- Include data from files

.. code:: rst

   .. rdf::
      type: <rdflib_type> 
      uri: [default: docname#number]
      display: all, raw, show, template
      template: templatename.j2

.. code:: rst

   .. rdf::
      type: jsonld
      display: raw
      
      {"@type": "Thing",
         "name": "Thingname",
         "description": "Thingdesc",
         "url": "https://github.com/westurner/sphinxcontrib-rdf",
      }

.. code:: rst

   #
	.. rdf::
      type: yamlld
      display: all

      @type: Thing
      name: Thingname
      description: Thingdesc
      url: https://github.com/westurner/sphinxcontrib-rdf


JSON-LD
--------
- [ ] Parse as JSON5 (comments, trailing commas)?

YAML-LD
--------
- [ ] Extend/fork rdflib-jsonld w/ yaml.load and yaml.dump support

Sphinx
--------
- [ ] Collect data from all rdf directives into named graphs <docpath.ext(s)>
- [ ] Collect data from all rdf directives into one large graph (implicit edges from rdf:uri to subjects therein)
- [ ] (requires extending docutils) shorthand syntax that doesn't require so much indentation

Shorthand syntax
------------------

Currently, I have this syntax in wrdrd/docs and westurner/tools:

.. code:: rst

   .. _refname1:
   .. index:: Subjectname

      Subjectname
      =============
      | Wikipedia:
      | Homepage:
      | Src: [git|hg] <url>
      | Docs:
      | Docs:

      Descriptino paragraph

      Extended description:

      - and e.g. list items


I would like to generate RDF from this with minimal syntax modifications
if possible.

- Starting attribute lines with ``|`` (``^\s*|\(.*\)``)
  is convenient but ambiguous/lossy because:

  - ``|`` signifies TODO
  - it doesn't support line continuations

- [ ] Is ``||`` reserved in the docutils syntax?

  .. code:: rst

     subject.name
     =============
     || attr: value
     || attr: value @en
     || attr: `<https://example.org>`__ @en

- [ ] To support RDF, we need to be able to specify language tags
  on repeated attribute instances
- [ ] How can we specify the @type of a subject heading?

  - Every heading implies skos:Concept
  - [ ] heading type directive that applies to all headings
  - [ ] read the ``|| @type`` attribute


  .. code:: rst

     .. setheadingtype:: http://schema.org/SoftwareApplication

     .. setheadingtype::
        type: ["http://schema.org/SoftwareApplication",
                 "http://schema.org/Organization"]



- If we're extending the syntax,
  maybe it'd be better to extend list items?

  .. code:: rst

     subject.name
     ============
     * | attr:value
     * : attr:value

Jupyter: nbmeta
=================
- [ ] Do the same within Jupyter notebooks
- [ ] ... "nbmeta"

- [ ] pygments-highlight raw rdf block
- [ ] display rdf with a generic template
- [ ] display rdf with a custom template
- [ ] write individual named graphs to files on disk
- [ ] aggregate all RDF output into accessible JSON-LD
- [ ] document-level structured metadata
- [ ] cell-level structured data

- [ ] Does it make more sense for sphinxcontrib-rdf to
  just extend from nbmeta?

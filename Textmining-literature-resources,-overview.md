EOL attribute datasets include a number of resources textmined from literature sources hosted by the [Smithsonian](https://repository.si.edu/), the [Biodiversity Heritage Library](https://www.biodiversitylibrary.org/), [Pensoft](https://pensoft.net/), and others.

# Source text formats
* Some sources have .txt immediately available (eg: [Biodiversity Heritage Library](https://www.biodiversitylibrary.org/))
    * text quality in born digital series and documents is treated as reliable
    * Documents digitized with Optical Character Recognition (OCR) vary in text quality; they may be either heavily curated or rejected
    * Some resources have .epub format available (eg: [Smithsonian contributions](https://repository.si.edu/handle/10088/796)); txt is extracted using the [Convertio](https://convertio.co/) API; text quality in these resources is treated as reliable
* Most remaining resources are .pdf only (eg: other SI Dspace documents). txt is extracted using pdftotext. 
    * Text quality of born digital pdf sources is treated as reliable
    * OCRed pdf sources vary in quality and may require additional curation
        * OCRed pdf sources with multiple columns or other text flow disruption are problematic and have not yet been attempted
# Levels of organization
* Resource (harvested into EOL as one dataset in DwC-A format): a book, monograph, journal or serial. [_Browse and download resource archives_](https://opendata.eol.org/dataset?tags=Textmined+literature)
* Document: data originating from one text file within a resource; may be a chapter, volume or issue; attribution metadata is determined per document
* Section: a segment of text within a Document which can be recognized by text patterns including stereotyped landmarks, particular text strings, and distribution of text and whitespace, and which can be parsed to yield facts pertaining to taxa; usually a species description or account, or a taxon checklist. A section may produce one or more attribute data records.
# Manual parameters
* Resources are selected by admin (eg: [Smithsonian Contributions to Zoology](https://repository.si.edu/handle/10088/5097), [North American Flora](https://www.biodiversitylibrary.org/bibliography/889))
* A Resource or a Document can be globally assigned ancestry data or attribute value constraints by admin
    * Taxa, eg: all taxa in [this document](https://repository.si.edu/handle/10088/5276) are descendants of [Pycnogonidae](https://eol.org/pages/6270).
    * Trait values: all geographic values in [this document](https://repository.si.edu/handle/10088/5276) are subclasses of [Middle America](http://www.geonames.org/3496393); all habitats values in [this document](https://repository.si.edu/handle/10088/5276) are subclasses of [marine](http://purl.obolibrary.org/obo/ENVO_00000447)
# Textmining tools
* Taxon names are detected using [Global Names Recognition and Discovery](https://github.com/GlobalNamesArchitecture/gnrd)
* Attribute terms (geography, habitat, growth form, life history, measures of size) are detected using the [Pensoft Annotator](https://annotator.pensoft.net/), using custom ontologies based on selections from [OBOFoundry](http://obofoundry.org/) ontologies, [geonames](https://www.geonames.org/), and [wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page). Selections for ontologies are based on terms already in use on EOL, neglecting terms that are likely to be ambiguous or easily misinterpreted
# Challenges
* Most of the cases where resources were not practical to parse or required a significant level of manual intervention were the result of heterogeneous document formatting. OCR may contribute to this, but deliberate changes in format over time for long lived publications are a more important source of this variation. An interactive annotation tool like Plazi's [GoldenGate](http://plazi.org/resources/treatmentbank/goldengate-editor/) may be the best solution for preparing resources in this category for textmining.
* Many older or less well preserved documents have sufficient error rates in their OCR that record loss due to missed taxon names or attribute terms is significant. A human-in-the-loop solution may be useful here also, but detecting candidate "false negative" sections remains an unsolved problem.
* So far, only the most "obvious" types of attribute data are being detected- primarily attributes where a single text string, usually the attribute value (eg: crepuscular) is sufficient by itself to strongly imply the fact in question (This taxon has a crepuscular circadian rythm). Attributes described by more elaborate semantic construction could be detected using [Natural Language Processing](https://en.wikipedia.org/wiki/Natural_language_processing).
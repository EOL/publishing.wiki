EOL attribute datasets include a number of resources textmined from literature sources hosted by the [Smithsonian](https://repository.si.edu/), the [Biodiversity Heritage Library](https://www.biodiversitylibrary.org/), [Pensoft](https://pensoft.net/), and others.

# Source text formats
* Some sources have .txt immediately available (eg: [Biodiversity Heritage Library](https://www.biodiversitylibrary.org/))
    * text quality in born digital series and documents is treated as reliable
    * OCRed series and documents vary in text quality; they may be either heavily curated or rejected
    * Some resources have .epub format available (eg: [Smithsonian contributions](https://repository.si.edu/handle/10088/796)); txt is extracted using the Convertio API; text quality in these resources is treated as reliable
* Most remaining resources are .pdf only (eg: other SI Dspace documents). txt is extracted using pdftotext. 
    * Born digital pdf sources can be treated as reliable
    * OCRed pdf sources vary in quality and may require additional curation
        * OCRed pdf sources with multiple columns or other text flow disruption are problematic and have not yet been attempted
# Levels of organization
* Resource (harvested into EOL as one dataset): a book, monograph, journal or serial 
* Document: one text file within a resource; may be a chapter, volume or issue; specific attribution metadata required, and pattern parameters for detecting text Sections
* Section: a segment of text which can be recognized by stereotyped landmarks, other content, and distribution of text and whitespace, and which can be parsed to yield facts pertaining to taxa; usually a species description or account, or a taxon checklist
# Manual parameters
* Resources are selected by admin (eg: [Smithsonian Contributions to Zoology](https://repository.si.edu/handle/10088/5097), [Bulletin of the Museum of Comparative Zoology](https://www.biodiversitylibrary.org/bibliography/2803))
* A Resource can be assigned ancestor filters by admin
    * Taxa, eg: all taxa in [this document](https://repository.si.edu/handle/10088/5276) are descendants of [Pycnogonidae](https://eol.org/pages/6270).
    * Trait values: all geographic values in [this document](https://repository.si.edu/handle/10088/5276) are subclasses of [Middle America](https://eol.org/terms/search_results?tq%5Bf%5D%5B0%5D%5Bot%5D=5671&tq%5Br%5D=record); all habitats values in [this document](https://repository.si.edu/handle/10088/5276) are subclasses of [marine](https://eol.org/terms/search_results?tq%5Bf%5D%5B0%5D%5Bot%5D=1409&tq%5Br%5D=record)
# Textmining tools
* Taxon names are detected using [Global Names Recognition and Discovery](https://github.com/GlobalNamesArchitecture/gnrd)
* attribute terms (geography, habitat, growth form, life history, measures of size) are detected using the [Pensoft Annotator](https://annotator.pensoft.net/), using custom ontologies based on selections from [OBOFoundry](http://obofoundry.org/) ontologies, [geonames](https://www.geonames.org/), and [wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page)
    * selections for ontologies are based on terms already in use on EOL, neglecting terms that are likely to be ambiguous or easily misinterpreted
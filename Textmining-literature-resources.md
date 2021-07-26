# Text sources
* Some sources have .txt immediately available (eg: [Biodiversity Heritage Library](https://www.biodiversitylibrary.org/))
** text quality in born digital series and documents is treated as reliable
** OCRed series and documents vary in text quality; they may be either heavily curated or rejected
** Some resources have .epub format available (eg: [Smithsonian contributions](https://repository.si.edu/handle/10088/796)); txt is extracted using the Convertio API; text quality in these resources is treated as reliable
* Most remaining resources are .pdf only (eg: other SI Dspace documents). txt is extracted using pdftotext. 
** Born digital pdf sources can be treated as reliable
** OCRed pdf sources vary in quality and may require additional curation
*** OCRed pdf sources with multiple columns or other text flow disruption are problematic and have not yet been attempted
# Levels of organization
* Resource (harvested into EOL as one dataset): a book, monograph, journal or serial 
* Document: one text file in a resource; may be a chapter, volume or issue; specific attribution metadata required, and pattern parameters for detecting text Sections
* Section: a segment of text which can be recognized by stereotyped landmarks, other content, and distribution of text and whitespace, and which can be parsed to yield facts pertaining to taxa; usually a species description or account, or a taxon checklist
# Manual parameters
Resources are selected by admin (eg: Smithsonian Contributions to Zoology, Bulletin of the Museum of Comparative Zoology)
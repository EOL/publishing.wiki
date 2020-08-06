A generic data connector enables textmining of attribute data from any EOL DarwinCore archive resource file containing text objects in the media file. The connector generates a new archive with the extracted trait data appended in occurrence and measurementOrFact files. 

The connector is currently equipped to find Habitat (http://purl.obolibrary.org/obo/RO_0002303) records using the [ENVO Ontology](http://environmentontology.org/). The textmining is followed by a human-curated processing step which filters out or remaps text strings we have found to be commonly misinterpreted.

To set up a new connector, the parameters needed are:

* resource title from the EOL opendata repository, for the text resource to be processed
* subjects of the articles to be selected for textmining
* numerical resource ID, preferably the one assigned by EOL. 
> e.g. FishBase is 395 based from https://eol.org/resources/395

> e.g. WoRMS is 459 based from https://eol.org/resources/459

eg: to process Distribution articles from [this resource](https://opendata.eol.org/dataset/amphibiaweb/resource/639efbfb-3b79-49e7-894f-50df4fa25da8):

{"resource":"AmphibiaWeb text", "subjects":"Distribution", "resource_id":"21"}

'subjects' can be pipe-delimited list of values, from the set: Associations, Behaviour, Biology, Conservation, ConservationStatus, Cyclicity, Cytology, Description, DiagnosticDescription, Diseases, Dispersal, Distribution, Ecology, Evolution, GeneralDescription, Genetics, Growth, Habitat, Key, Legislation, LifeCycle, LifeExpectancy, LookAlikes, Management, Migration, MolecularBiology, Morphology, Physiology, PopulationBiology, Procedures, Reproduction, RiskStatement, Size, TaxonBiology, Threats, Trends, TrophicStrategy, Use



Welcome to the ias-dwc-proposal wiki!

### Comments related to the Global Invasive Species Information Network (GISIN)
GISIN has done some considerable work proposing data standards related to alien species and invasions.

All the GISIN concepts and proposed controlled vocabularies are available here:
[http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Concept_Table.php?WebSiteID=4](http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Concept_Table.php?WebSiteID=4)

[http://tools.gbif.org/dwca-validator/extension.do?id=http://www.gisin.org/IASProfile/SpeciesStatus](http://tools.gbif.org/dwca-validator/extension.do?id=http://www.gisin.org/IASProfile/SpeciesStatus)

The addition of a new controlled vocabulary to `establishmentMeans` is similar to the GISIN concepts of "[mode](http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Concept_Info.php?ConceptID=82&CallingPage=Concept_Table.php%3FModelID%3D0%26DisplayMode%3DConcepts)" and "[mechanism](http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Concept_Info.php?ConceptID=105&CallingPage=Concept_Table.php%3FModelID%3D0%26DisplayMode%3DConcepts)". However, there are no vocabularies associated with these. This does suggest that an alternative to a hierarchical vocabulary for `establishmentMeans` is to split the concept into two fields "mode" and "mechanism".

The term `occurenceStatus` seems to be equivalent to the GISIN concept of "persistence" and does not seem incompatible with it.

The addition of a new term `origin` seems to be the same as the GISIN concept for "[origin](http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Concept_Info.php?ConceptID=1&CallingPage=Concept_Table.php%3FModelID%3D0%26DisplayMode%3DConcepts)".

The terms GISIN terms "origin" and "persistence" are mentioned in GBIF Darwin Core extensions for SpeciesStatus [http://tools.gbif.org/dwca-validator/extension.do?id=http://www.gisin.org/IASProfile/SpeciesStatus](http://tools.gbif.org/dwca-validator/extension.do?id=http://www.gisin.org/IASProfile/SpeciesStatus). 
This documentation may need to be reconciled if these proposed changes are made.
~~~~qgroom
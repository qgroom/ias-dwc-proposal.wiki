This is a summary of key points from the discussion of this IAS proposal on the tdwg-content mailing list and elsewhere.

Contributors: Robert Guralnick, Donald Hobern; Melodie McGeoch; Chuck Miller; Gil Nelson; Francisco Pando; Tim Robinson, Annie Simpson and Ramona Walls.

### Specifics of the proposal
Q: Should "origin" be subcategorised into before and after 1500?

A: This is an novel addition to the IUCN vocabulary for "origin", but it does make the "origin" vocabulary consistent with the IUCN terms for occurrenceStatus which also has the distinction of "Extinct (post 1500)"([http://s3.amazonaws.com/wiki_docs/Presence,%20Seasonal%20and%20Origin%20Attributes%20for%20Species%20Ranges.pdf])(http://s3.amazonaws.com/wiki_docs/Presence,%20Seasonal%20and%20Origin%20Attributes%20for%20Species%20Ranges.pdf).
For some parts of the world this is more useful, but 1500 marks the beginning of the modern era and is a possible start date for the Anthropocene.

Q: Including absence in DwC could lead to inclusion of many unnecessary absence records in GBIF.

A: The change to the vocabulary of occurrenceStatus removes the term absent from the controlled vocabulary, so it should improve the situation.

Q: the hierarchical vocabulary in establishmentMeans is a questionmark?

A: this pathway vocabulary seems popular with other invasive species biologists, but flat files are not ideal for hierarchical vocabularies. Nevertheless, I don't see major problems in this case.

### Other initiatives
The Global Invasive Species Information Network (GISIN) has worked for several years on standards, vocabularies for IAS data. This can be browsed at [http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Protocol_Home.php?WebSiteID=4](http://www.gisin.org/cwis438/websites/GISINDirectory/Tech/Protocol_Home.php?WebSiteID=4)
Regarding this proposal the section on species occurence is relevant [http://tools.gbif.org/dwca-validator/extension.do?id=http://www.gisin.org/IASProfile/SpeciesStatus](http://tools.gbif.org/dwca-validator/extension.do?id=http://www.gisin.org/IASProfile/SpeciesStatus)

[PlinianCore](https://github.com/PlinianCore) is working on standards suitable for describing IAS data.

GBIF, IUCN and GIASIP have been working making some standardised checklist datasets using standards from the Invasive Species Specialist Group (IUCN SSC ISSG).
See: Pagad, S., Genovesi, P., Carnevali, L., Scalera, R., Clout, M., Katsanevakis, S., & Roy, H. (2015). IUCN SSC Invasive Species Specialist Group: invasive alien species information management supporting practitioners, policy makers and decision takers. Management of Biological Invasions, 6(2), 127-135. ([http://dx.doi.org/10.3391/mbi.2015.6.2.03](http://dx.doi.org/10.3391/mbi.2015.6.2.03)).”
Current datasets are available on [http://giasip.gbif.org/](http://giasip.gbif.org/) as test cases.
Vocabularies for invasiveness is here [http://rs.gbif.org/sandbox/vocabulary/issg/invasiveness.xml](http://rs.gbif.org/sandbox/vocabulary/issg/invasiveness.xml)
and status is here [http://rs.gbif.org/sandbox/vocabulary/issg/status.xml](http://rs.gbif.org/sandbox/vocabulary/issg/status.xml).

Also should align the vocabulary with the Essential Biodiversity Variable initiative ([http://geobon.org/essential-biodiversity-variables/what-are-ebvs/](http://geobon.org/essential-biodiversity-variables/what-are-ebvs/)), ([www.invasionevs.com](www.invasionevs.com)).
### Requirement for change
There is a need to demonstrating that there is a community and use cases that need these changes.
There are uses involving the calculation of essential variables for invasion monitoring; red-listing; horizon scanning for potential invasions and early warning of invasions.
For example, the Florida Exotic Pest Plant Council needs to know how plant has become established and whether is displacing native flora to list a plant species as invasive.
###The context of terms and vocabularies
It is important to distinguish the usages of these terms for different purposes. They have, often subtlety, different meanings when used in the context of individual observations; regional checklists and species descriptions. It may be useful to explain these differences in the DwC documentation.
### Darwin Core and controlled vocabularies
There is uncertainty, a lack of clarity and concerns about imposing controlled vocabularies for DwC terms. This is a general issue for the whole of DwC. Clearly, automation, aggregation and clarity are improved by further standardisation. However, imposing limitations might restrict the use of DwC, stifle innovation and reduce its flexibility. The flexible use of controlled vocabularies also has the advantage that the DwC terms can remain more stable.

A possible way to improve the situation would be to add use-case-based standard vocabularies. This is what AppleCore is trying to achieve as DwC guidelines specifically for herbaria ([https://github.com/tdwg/applecore](https://github.com/tdwg/applecore)).

The [Biological Collections Ontology](http://www.ontobee.org/ontology/BCO) (BCO) is also a way of testing vocabularies within and across domains, though lack of maintenance resources is a problem.

Which set of DwC fields could we consider “core” so that we can standardise them to everyone’s benefit?

# What was found: Owner held home memory

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 1 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
Weak. The 15-household study shows people want control over robot data (https://arxiv.org/abs/2602.16975), but not that they want to carry it to another brand. European law gives owners some data rights, yet a law firm says fully processed 3D maps are excluded more often than not (https://cms.law/en/deu/legal-updates/data-act-and-physical-ai-who-owns-the-data-from-connected-robots). I found no family, robot maker or landlord asking for a portable home memory.

## Who might pay
Unclear for homes, because few households own even one general helper robot and robot makers gain from keeping the data. The likelier payer is an industrial site or shop running several robot brands, and MultiSet AI and Auki already sell there.

## What the second check changed
The status holds, but 'not for homes' was too strong. OlloBot's OlloNi SS1 puts what the robot has learned about a family in a removable module that the owner physically holds, though it is described only as moving to a future robot of the same brand and says nothing about lending parts of it. The Matter smart-home standard already lets certified robot vacuums share their room and zone names with compatible apps; one tracker lists 167 certified devices from 11 brands. A small open-source project, Spatial Home, plans a portable home model shared with robots by permission, but robot support is listed as later work. MultiSet checks out: robots from different makers use the same map and the customer owns the scans, but it is built from the site's scans and records and gives position and asset information, not what a robot has learned about how things behave. I lowered the promise to 1: I found no household, landlord or robot maker asking to carry this between brands, a quick re-scan plus room names covers most of the need, and the one robot maker offering portable memory keeps it inside its own brand.

## Closest matches
- [OlloBot, OlloNi SS1 'Red Heart' module](https://www.foxnews.com/tech/ai-robot-pet-could-know-your-family-too-well) (company, near): A home robot pet keeps its long-term family memories in a removable module with 64GB of storage that the company says can be moved into a future OlloBot; I read a news article, not the company's own page, and saw nothing about other brands or partial sharing.
- [Matter standard, Service Area feature](https://www.matteralpha.com/matter/clusters/service-area) (other, near): Lets certified robot vacuums from different brands show their rooms and zones to any compatible smart-home app; the page describes sharing with apps, not one robot loading another robot's map.
- [Spatial Home](https://github.com/Robertg761/spatial-home) (open source, near): An early open-source project for a portable model of a home's rooms, doors and devices, stored locally first, with permission-controlled sharing to robots listed as a later step; it has 2 GitHub stars.
- [HomeBody (Stanford and Caltech)](https://robot24.com/stanford-caltech-give-humanoid-spatial-memory-for-household-tasks) (paper, loose): A research system that gives one humanoid robot a lasting memory of where things are in an unfamiliar kitchen; the part of the article I read does not mention owner control or sharing between brands.
- [Vektor Memory essay, 'Who Owns Your Robot's Brain?'](https://vektormemory.substack.com/p/who-owns-your-robots-brain-the-memory) (other, loose): An opinion piece asking who should own what a home robot learns about a household; I read about the first third, and it is one author's argument and not evidence of customers.
- [MultiSet AI](https://multiset.ai/shared-site-map-vs-robot-maps) (company, near): Sells a shared site map, called the site's 'live memory', that robots from different makers, drones, phones and AI agents all use; its homepage says it can run inside the customer's own network with role-based access. It targets industrial sites, not homes, and holds maps and asset records rather than a learned model.
- [Auki, posemesh domains](https://aukilabs.com/community/news/the-posemesh-introducing-domains) (company, near): Lets the owner of a space create a digital map of it, host it themselves for privacy, and let visiting devices use it; a separate Auki guide shows a robot using such a map to find its position and route, and names apartments among possible places. The current business is mainly shops.
- [Proscenic data-sharing notice under the EU Data Act](https://www.proscenic.com/pages/eu-data-act-transparency-declaration) (other, loose): A robot vacuum maker says its cleaning robot produces a cleaning map and path, and that owners can export their data or share it continuously with another company through a QR code authorisation.
- [MEMORA (arXiv 2607.14252)](https://arxiv.org/abs/2607.14252) (paper, near): Builds a lasting memory of one person's home, objects and habits from first-person video and shows it can guide a different device, a physical robot, in planning; the paper warns that such a memory creates real privacy exposure. It does not build ownership or lending controls.
- [Household robot privacy study (arXiv 2602.16975)](https://arxiv.org/abs/2602.16975) (paper, loose): Design sessions with 15 households found that people did not trust robots or their makers with household data and wanted authority and clear controls over it.

## Turned out not to match
- MultiSet AI: a real product and correctly 'near', but it holds scans, positions and asset records, not what robots have learned about a place.
- Auki domains: the page opened is a 2024 announcement about a shared coordinate system that devices join by scanning QR codes, with crypto-token rewards. It supports owner hosting, not a learned memory or limited lending.
- Proscenic data notice: exporting a cleaning map under EU law is not a shared home memory; the first answer already rated it 'loose'. I did not reopen it.

## LLM companies it came from
Egoist Machines, First Person Labs, OriginalVoices, Second, eComID, Minds, Linx Security, Twin1 AI

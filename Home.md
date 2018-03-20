![](http://www.buzzbang.science/static/images/logo.png)
# Notes for potential GSOC students

* Please read this wiki and the various links to get a feel for this project.
* Please set up the crawler and the frontend.  The crawler only fetches a very small number of pages (though beta.synbiomine.org is temporarily broken, so you may have to comment this out until I get it fixed shortly).
* This is a project that will eventually crawl Bioschemas markup embedded in InterMine (only with dev instances in the GSOC timeframe), but it is a separate set of projects from InterMine itself.  It's also intended that Buzzbang will crawl many other life sciences websites embedding Bioschemas information.
* There are very few life sciences websites currently embedding Bioschemas data, and this is subject to change.  For the GSOC timeframe, the likely crawl target will be the [EBI's biosamples website](https://www.ebi.ac.uk/biosamples/).  This is much larger than any crawl target to date, so will need careful thinking about scalability.  It's not necessary that a GSOC target can complete a crawl, but that it should be capable of doing so in a reasonable timeframe given reasonable server and network resources.  That said, the results of an ongoing crawl must be searchable.
* We can assume that pages on the EBI site can be found via its sitemap.xml.  Therefore, in the GSOC timeframe there is no strict need for a more sophisticated link-following crawl, or one that needs to render the page in a headless web-browser before extracting the JSON-LD.  However, it would be for a proposed design to anticipate that possibility later on.
* Bioschemas and this project are actively evolving, so expect change!  Priorities may shift and some features become more important and others much less so.  Other InterMine GSOC projects may be more stable if you prefer a more predictable environment.  However, Buzzbang allows a contribution to a developing area with relatively little existing code where there are currently few other competing projects.
* I like design and code that are as simple as possible but not too simple.  So, focus on the present requirement (crawling, indexing and searching the large amount of JSON-LD in the EBI biosamples database), don't propose a complex design that tries to cover every possible eventuality (some of these may never occur, others may make the code more difficult to understand).  At the same time, try and be careful not to create a design that makes future extension difficult.
* Please feel free to ask me (justincc AT intermine.org) any questions.

# Presentation

* I (justincc) recently made a [presentation on Buzzbang](https://docs.google.com/presentation/d/17O8ICYNfZJwxeWj6zUdlo-zFjkrFvSb2QL5Z6nPHYcA/edit?usp=sharing) at the [Bioschemas Samples hackathon](http://bioschemas.org/meetings/2018-05_SamplesHackathon/).  At some point the relevant architectural bits will be transferred into this wiki.
* I also [wrote a blogpost](http://justincc.org/a-buzzbang-tinged-report-on-the-ebi-bioschemas-samples-hackathon/) about this meeting.

# State of play

[schema.org](http://schema.org) is a community project to develop a set of schemas that can be embedded in webpages, in formats such as JSON-LD, RDFa and Microdata. Example schemas include `Movie`, `Store` and `Product`. Among other usecases, this embedded data can then be crawled by search engines such as Google and Yandex, and used to return useful structured results on queries (such as the information boxes you see on some Google search results).

[Bioschemas](http://bioschemas.org) is a community project by the life sciences community to specify how schemas from schema.org can be used to markup life sciences information.  As such, it has 2 aspects:

1. When using existing schema.org schemas, such as `DataCatalog` and `Dataset`, Bioschemas will specify which properties are mandatory, which optional and the cardinality of properties.  This is because schema.org itself specifies none of these things.
1. In some cases, Bioschemas will come up with new schemas, such as `BioChemEntity` to describe biological and chemical entities, where nothing suitable pre-exists in schema.org. Once these have gone through review by the Bioschemas community, they will also be suggested to the main schema.org community.

Bioschemas is an extremely young project. As such, the specifications are subject to considerable change and some are not final (in particular `BioChemEntity`). In addition, very few life sciences information sources have yet implemented this markup. Nonetheless, bsbang-crawler is an alpha project to start crawling this data so that it can then be searched in the companion frontend project, and later on possibly joined together using embedded ontology terms in the form of a knowledge graph.

As an alpha project, bsbang-crawler is itself subject to considerable change. Until now, the crawler has been custom written. However, this is a poor choice for future scalability and maintainability, so whilst there might be a bit more work done on the custom crawler code, we are actively looking at a [[Transition to an established crawler package]].

There is a companion [bsbang-frontend](https://github.com/justinccdev/bsbang-frontend) companion project which is a very simple Google-like search engine on top of the extracted data.

# Limitations
Buzzbang, certainly at this stage, will only crawl JSON-LD markup, no other page scraping will be performed - if it isn't in the markup then it won't be extracted.  This is a deliberate design choice to keep the crawler simpler and encourage markup in Bioschemas, which is the whole point of Bioschemas.

# Life sciences websites with Bioschemas markup
Some sites have initial markup, chiefly those listed in https://github.com/justinccdev/bsbang-crawler/blob/dev/conf/default-targets.txt.  However, this is very limited in scope.  The most promising set of sites for initial markup are samples databases.  As shown on the [Bioschemas front page](http://bioschemas.org), there is an event on 15-16 March 2018 to introduce the Bioschemas Sample schema to [Biobanks](https://en.wikipedia.org/wiki/Biobank), for their feedback and to help them implement markup on their sites if they choose to do so.  This may result in a large amount of useful real-world markup that Buzzbang can crawl.

# Related work
* Federico has done [some parallel work on scraping Bioschemas markup with Scrapy](https://github.com/BioSchemas/bioschemas-scraper). We need to assess this and see how it could be incorporated into the next stage of Buzzbang.

# References
* [Schema.org: Evolution of Structured Data on the Web](https://queue.acm.org/detail.cfm?id=2857276) - A good introduction to schema.org, the parent project to Bioscheams.
* [Bioschemas Introduction and Update](https://drive.google.com/file/d/0Bw_p-HKWUjHoYU5RN1U3SGxjTGc/view) - Rafael Jiminez's bioschemas presentation.  Worth reviewing (unfortunately there is no paper available for bioschemas yet).
* [Bioschemas website](https://bioschemas.org) - Worth reviewing to get a feel for what Bioschemas is.  The website is currently being updated.
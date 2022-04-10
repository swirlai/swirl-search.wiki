# What is Federated Search?

[Federated search](https://en.wikipedia.org/wiki/Federated_search) is a technical approach in which a "federator" accepts a search from some user or system and brokers ("federates") the search with other search engines -- waiting for replies from all, then returning a unified result set, ideally with the best results ranked first.

Federated search is very different from traditional ["enterprise" search](https://en.wikipedia.org/wiki/Enterprise_search) which involves [extracting content from every source](https://en.wikipedia.org/wiki/Extract,_transform,_load), mapping it to a new schema and then [indexing it](https://en.wikipedia.org/wiki/Search_engine_indexing). That takes months and often costs millions of dollars. Federated search leaves the data where it is and relies on the silo's own search or query engine to get access. Federation takes a fraction of the time and cost, and the reality is, users may not notice a difference in quality. As a developer, data scientist or engineering manager who has worked with enterprise search before, you will notice how much more time you have to work on other things...

# What is SWIRL?
[SWIRL](https://github.com/sidprobstein/swirl-search/) is an open source, federated search engine, designed to make it quick and easy for developers and data scientists to add federated search to their applications, platforms or data science environments - with little or no code required, especially for common search engines like Elastic or SOLR. (And when you do have to write code, SWIRL makes it simple by providing examples you can copy and modify for your own purposes - all in python.)

# Glossary

| Term | Meaning | 
| ---- | ------- |
| SearchProvider | An object defining some searchable source. It includes metadata identifying the type of connector used to search the source and more. |
| Search | An object defining a query that some user or system desires to have run. It includes the query_string with the actual text, and metadata. Most of the metadata is optional.|
| Query | Search engines make a distinction between the act of searching, and what goes into a search. The user's keywords or other search terms are usually referred to as a query. SWIRL follows this convention whenever possible, but, at times, may refer to a search as a query. Sorry about that.|
| Connector | A SWIRL module that can connect to, and query, a particular type of source provider. Connectors are a wrapper around some existing python package such as request.get or elasticsearch.|
| Processors | a SWIRL module that can process search (query) or result content, in source-specific or generic format. They transform whatever they accept in various ways, for example removing control characters from a search, or spell checking it, re-mapping source provider result format's to SWIRL's, and much more.|
| Result | An object defining results from one SearchProvider during the federated search process in response to the creation of a Search object. It includes metadata about the SearchProvider. Much of the metadata is optional.|
| Mixer | A SWIRL module that organizes results from multiple SearchProviders into a unified result set. It includes metadata from all SearchProviders as well as the Search itself.| 

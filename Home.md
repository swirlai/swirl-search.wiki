![SWIRL Logo](https://raw.githubusercontent.com/sidprobstein/swirl-search/main/docs/images/swirl_logo_1024.jpg)

<strong>SWIRL is the first open source, [Federated Search Engine](https://en.wikipedia.org/wiki/Federated_search)!</strong>

# What is Federated Search?

[Federated search](https://en.wikipedia.org/wiki/Federated_search) is a technical approach in which a search engine or "broker") accepts a query from some user (or system) and then distributes the search to other search engines and waits for the response before delivering a normalized, unified and ideally relevancy-ranked set of results.

![Federated search diagram](https://raw.githubusercontent.com/sidprobstein/swirl-search/main/docs/images/federation_diagram.png)

The federated approach differs from traditional [enterprise search engines](https://en.wikipedia.org/wiki/Enterprise_search) that process [copies of all the source data](https://en.wikipedia.org/wiki/Extract,_transform,_load) and [index it](https://en.wikipedia.org/wiki/Search_engine_indexing), which can be costly. 

Federation leaves the data where it is and relies on each silo's own search engine to get access. This makes Federation less suited for deep navigation - across a large e-commerce or data set catalog, for example - but ideal for delivering cross-silo search solutions with a fraction of the effort. For example federated search is excellent for information enrichment, entity analysis (such as competitive, customer, industry or market intelligence), content analytics. 

Federated search can also be used to integrate unstructured data for applications like content curation as well as data science and machine learning.

# What is SWIRL SEARCH?

[SWIRL SEARCH](https://github.com/sidprobstein/swirl-search) is the first federated search engine to be released under the Apache 2.0 license. 

Built on the python/django/rabbit/celery stack, and available as a Docker image, SWIRL includes connectors to [elastic](https://www.elastic.co/), [apache solr](https://solr.apache.org/), [Postgresql](https://www.postgresql.org/), [Sqlite3](https://www.sqlite.org/index.html) and generic HTTP/GET/JSON, plus configurations to use them with services like Google PSE, NLResearch.com, newsdata.io and more.

![SWIRL Providers](https://raw.githubusercontent.com/sidprobstein/swirl-search/main/docs/images/swirl_providers_focus.png)

Use SWIRL's swagger'd APIs to run searches and track their progress in real-time, then retrieve unified results, re-ranked by SWIRL's built-in cosine-vector similarity based on [Spacy](https://spacy.io/), plus term and phrase boosts. 

![SWIRL Results](https://raw.githubusercontent.com/sidprobstein/swirl-search/main/docs/images/swirl_results_focus.png)

SWIRL provides a swirl_score and swirl_rank for each item, as well as the original source's ranking, so users can see instantly what was most relevant across all sources. 

Search developers can render the JSON results in any existing UI or framework, without having to normalize the field names. Data scientists and engineers, search managers, analysts and implementers who have worked with elastic or solr will find it easy to add results from any source with a typical search API to their existing search infrastructure. 

# Further Reading

* [User's Guide](2.-User-Guide.md)
* [Developer's Guide](3.-Developer-Guide.md)
* [Object Reference](4.-Object-Reference.md)
* [Admin Guide](5.-Admin-Guide.md)

# Support

* [Create an Issue](https://github.com/sidprobstein/swirl-search/issues) if something doesn't work, isn't clear, or should be documented - please [report it](mailto:swirl-support@probstein.com)!

* Paid support, modules and implementation services for SWIRL SEARCH are available. Please [contact SWIRL](mailto:swirl@probstein.com) for more information!

<br/>

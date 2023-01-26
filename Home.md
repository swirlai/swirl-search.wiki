# What is Federated Search?

[Federated search](https://en.wikipedia.org/wiki/Federated_search) is a technical approach in which a search engine (or "broker") accepts a query from some user (or system), distributes the query to other search engines, waits for the responses, then returns a normalized, unified and ideally relevancy-ranked set of results.

![Federated search diagram](https://raw.githubusercontent.com/sidprobstein/swirl-search/main/docs/images/federation_diagram.png)

The federated approach differs from traditional [enterprise search engines](https://en.wikipedia.org/wiki/Enterprise_search) that process [copies of all the source data](https://en.wikipedia.org/wiki/Extract,_transform,_load) and [index them](https://en.wikipedia.org/wiki/Search_engine_indexing), which can be costly. 

Federation leaves the data where it is and relies on each silo's own search engine to get access. This makes federated search less suited for deep navigation - across a large e-commerce or data set catalog, for example - but ideal for delivering cross-silo results with a fraction of the effort. It is also excellent for information enrichment, entity analysis (such as competitive, customer, industry or market intelligence) and integrating unstructured data for content curation, data science and machine learning applications.

# What is SWIRL SEARCH?

[SWIRL SEARCH](https://github.com/sidprobstein/swirl-search) is the first federated search engine to be released under the Apache 2.0 license. 

Built on the Python/Django/RabbitMQ/Celery stack, and available as a Docker image, SWIRL includes connectors to [Elastic](https://www.elastic.co/), [Apache Solr](https://solr.apache.org/), [PostgreSQL](https://www.postgresql.org/), [SQLite3](https://www.sqlite.org/index.html) and generic HTTP/GET/JSON, plus configurations to use them with services like Google PSE, NLResearch.com, NewsData.io and more.

![SWIRL Providers](https://raw.githubusercontent.com/sidprobstein/swirl-search/main/docs/images/swirl_providers_focus.png)

Use SWIRL's Swagger'd APIs to run searches and track their progress in real-time, then retrieve unified results re-ranked by SWIRL's built-in cosine-vector similarity based on [Spacy](https://spacy.io/), plus term and phrase boosts. 

![SWIRL Results](https://raw.githubusercontent.com/sidprobstein/swirl-search/main/docs/images/swirl_results_focus.png)

SWIRL provides a `swirl_score` and `swirl_rank` for each item, as well as the original source's ranking, so users can see instantly what was most relevant across all sources. 

Search developers can render the JSON results in any existing UI or framework, without having to normalize the field names. Data scientists and engineers, search managers, analysts and implementers who have worked with Elastic or Solr will find it easy to add results from any source with a typical search API to their existing search infrastructure. 

# Documentation Wiki

:small_blue_diamond: [Quick Start](https://github.com/sidprobstein/swirl-search/wiki/1.-Quick-Start) :small_blue_diamond: [User Guide](https://github.com/sidprobstein/swirl-search/wiki/2.-User-Guide) :small_blue_diamond: [Developer Guide](https://github.com/sidprobstein/swirl-search/wiki/3.-Developer-Guide) :small_blue_diamond: [Admin Guide](https://github.com/sidprobstein/swirl-search/wiki/4.-Admin-Guide)

# Support

:small_blue_diamond: [Join SWIRL SEARCH #support on Slack!](https://join.slack.com/t/swirlsearch/shared_invite/zt-1n7xophls-F4SzYecGniOFB95xI6WlAw)

:small_blue_diamond: [Create an Issue](https://github.com/sidprobstein/swirl-search/issues) if something doesn't work, isn't clear, or should be documented

:small_blue_diamond: Email: [support@swirl.today](mailto:support@swirl.today) with issues, requests, questions, etc. - we'd love to hear from you!
<br/>

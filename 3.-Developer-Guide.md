# Architecture

![SWIRL Federated Search Architecture](https://github.com/sidprobstein/swirl-search/blob/main/docs/images/swirl_arch.png)

# Workflow

1. Create a Search using http://localhost:8000/swirl/search/

A POST to /swirl/search creates a new Search object. This invokes the create method in [swirl/views.py](../swirl/views.py):

```
        serializer = SearchSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        serializer.save()
        search_task.delay(serializer.data['id'])
        return Response(serializer.data, status=status.HTTP_201_CREATED)
```

This code creates the object, then invokes Celery task search_task, defined in [swirl/tasks.py](../swirl/tasks.py). This method executes the federated search, asychronously. 

2. SWIRL responds immediately with the id of the newly created Search object. 

```
    {
        "id": 56,
        "date_created": "2022-03-04T17:50:04.283994-05:00",
        "date_updated": "2022-03-04T17:50:06.317787-05:00",
        "query_string": "user-query-here"
        ...
```

It is up to developer to poll this object using the returned id until Search.status ends in _READY. 
As a guideline, this generally takes 5 seconds.

For more information refer to the section on [Search Status](#search-status).

3. Asynchronously, a celery worker executes search_task(). 

```
from .search import search

@shared_task(name='search', ignore_result=True)
def search_task(search_id):
    logger.info(f'{module_name}: search_task: {search_id}')  
    return search(search_id)
```

4. search_task calls [swirl/search.py's search function](../swirl/search.py) which:

* Executes pre-query processing, using the specified Search.pre_query_processor. This is intended to occur before provider specific federation.
* Executes the federation process by creating one Celery task for each SearchProvider specified in the Search.searchprovider_list; the task calls the SearchProvider federate method:

```
@shared_task(name='federate', ignore_result=True)
def federate_task(provider_id, provider_name, provider_connector, search_id):
    logger.info(f'{module_name}: federate_task: {provider_name}.{provider_connector}')  
    return eval(provider_connector).search(provider_id, search_id)
```

* Search.py then waits for all federate tasks to report success by polling the Search and Result objects in the database:

```
    while 1:        
        # get the list of result objects
        results = Result.objects.filter(search_id=search.id)
        if len(results) == len(providers):
            break
        if len(results) > 0:
            at_least_one = True
        ticks = ticks + 1
        search.status = f'FEDERATING_WAIT_{ticks}'
        search.save()    
        time.sleep(1)
        if ticks > 5:
            error_flag = True
            failed_providers = []
            responding_provider_names = []
            for result in results:
                responding_provider_names.append(result.searchprovider)
            for provider in providers:
                if not provider.name in responding_provider_names:
                    failed_providers.append(provider.name)
            logger.warning(f"{module_name}: timeout waiting for: {failed_providers}")
            break
    # end while
```

:key: SWIRL uses the sqlite database to manage federation because we weren't able to get Celery to work properly :\

If you want to help with that please [contact support](#get-support)!

---------- 

:clock1: Everything after this proceeds asynchronously...

---------- 

5. While search.py waits for results, each federate_task calls the search() method of the associated connector. 

```
from .connectors import *

@app.task(name='federate')
def federate_task(provider_id, provider_name, provider_connector, data):
    return eval(provider_connector).search(provider_id, data)
```

Each connector search() method:

* Prepares the query by applying the specified Search.query_processor which updates Search.query_string_processed

SWIRL processors are invoked using an eval function:

```
    processed_query = eval(provider.query_processor)(search.query_string_processed)
```

* Prepares the query by binding SearchProvider and Search items like the url or the query_string with the 
specified query_template. Templates use python {} variable format. 

Here is an example taken from a Google PSE provider:

```
    "url": "https://www.googleapis.com/customsearch/v1",
    "query_template": "{url}?cx={cx}&key={key}&q={query_string}",
    "query_mappings": "cx=0c38029ddd002c006",

```

Query construction involves parsing the query_template and replacing variables from the SearchProvider and Search objects. 
Currently url and query_string are hard wired replacements, while others are taken from the SearchProvider.query_mappings and credentials.

The function bind_query_mappings in [swirl/connectors/utils.py](../swirl/connectors/utils.py) is used for this.

* Connects to the SearchProvider as configured 
* Executes the query and gathers results

The query is sent using the method embedded in the connector code - for example, from the [OpenSearch connector](../swirl/connectors/opensearch.py):

```
    response = requests.get(query_to_provider)
    if response.status_code != HTTPStatus.OK:
        message = f"Error: request.get returned: {response.status_code} {response.reason}"
        logger.error(f'{module_name}: {message}')
        return message
```

* Prepares the 'retrieved' and 'found' counts
* Normalizes results to the SWIRL schema using the specified Search.result_processor

This follows the same invokation as with query_processors above. Result_processors differ from query_processors in that they accept a single provider's raw result list and return a set of normalized SWIRL result dictionaries, ready to be stored. 

From [swirl/connectors/generic.py](../swirl/processors/elastic.py):

```
        for result in json_results:
            swirl_result = create_result_dictionary()
```

Thereafter processors handle mappings of keys & values from the raw results, to the SWIRL result schema. 

Consult the Object Reference for [Processors](#processors) for more information.

* Stores the normalized results in the SWIRL database, as Result objects - it is possible to retrieve them individually immediately using R

Storing results is the last step for search() methods:

```
        result = save_result(search=search, provider=provider, query_to_provider=query_to_provider, messages=messages, found=found, retrieved=retrieved, provider_results=provider_results) 
```

---------- 

:clock1: Everything after this proceeds synchronously again...

---------- 

6. When all federate_tasks are complete, search.py calls the specified Search.post_result_processor to highlight and score results.

7. When post-result processing is completed, search.py sets the Search.status to PARTIAL_RESULTS_READY or FULL_RESULTS_READY, depending on provider
responses. 

At this point, a mixed result set is available using a [result mixer](#mixers). 

This involves a URL like: http://127.0.0.1:8000/swirl/results/?search_id=1

[swirl/view.py](../swirl/views.py) resolves the URL request to retrieve results using the module [swirl/urls.py](../swirl/urls.py) which maps the URL to a ViewSet. 
In this case, it is the Result view set. Users can retrieve individual result sets by adding the id of the result set to the url. 

Adding search_id to the Result URL invokes the result_mixer specified in the Search, which serves up unified results:

```
            if Search.objects.filter(id=search_id).exists():
                search = Search.objects.get(id=search_id)
                if search.status.endswith('_READY'):
                    finished_results = Result.objects.filter(search_id=search_id)
                    if otf_result_mixer:
                        # call the specifixed mixer on the fly otf
                        results = eval(otf_result_mixer)(finished_results, search.results_requested)
                    else:
                        # call the mixer for this search provider
                        results = eval(search.result_mixer)(finished_results, search.results_requested)
```

Mixers read all the Result objects from a single Search, since they are linked by search_id, and organizes them in various ways, before returning a JSON structure that the Result View handles from there. 

# Search Status

While SWIRL asychnronously executes a bunch of search() tasks, the Search Status - Search.status, more precisely - is updated in real time. 
The following table explains the different status messages that may be observed.

| Status | Meaning | 
| ------ | ------- |
| DRAFT | Search is stored, but not to be run |
| NEW_SEARCH | Search is to be run immediately upon creation; this is the default |
| PRE_PROCESSING | SWIRL is preparing to federate the query |
| ERR_NO_PROVIDERS | Search failed because no SearchProviders were defined or specified (perhaps in Search.searchprovider_list?) |
| PRE_QUERY_PROCESSING | SWIRL is running the specified processor prior to federating the query |
| FEDERATING | SWIRL is federating the query - provisioning Celery workers with Connectors etc |
| FEDERATING_WAIT_n | SWIRL has been waiting for at least 3 seconds, plus 1 for every n in the status |
| POST_RESULT_PROCESSING | SWIRL is running the specified processor after federating the query |
| RESCORING | SWIRL is re-running the post-result processor for this query to re-score existing (saved) results |
| PARTIAL_RESULTS | SWIRL has received results from some providers, but not all, and those providers will not or cannot reply |
| ERROR_NO_RESULTS | SWIRL has not received results from any provider |
| FULL_RESULTS | SWIRL has received all results from all providers |
| PARTIAL_RESULTS_READY | SWIRL has finished processing results from providers who responded |
| FULL_RESULTS_READY | SWIRL has finished processing results from all providers | 

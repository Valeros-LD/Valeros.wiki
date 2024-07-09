## Searching
1. The user enters a search query in the **search input component** (`src/app/components/search-input`).
[[_Files/Pasted image 20240709161148.png]]
2. On `(keyup.enter)` or on `(click)` of the search button, the component's `onSearch` function is triggered, which uses the Angular `router` to navigate away from the home introduction (`/home`) to `/` with the search query as a query parameter (e.g., `https://view-a-LOD.com?q=Margaretha`).
3. Based on the route change, the **home intro** component (`src/app/components/home-intro`) is now hidden in the **search** component (`src/app/components/views/search`).
[[_Files/Pasted image 20240709161315.png]]
4. In the **search service** (`src/app/services/search/search.service.ts`), a subscription to route changes (`initSearchOnQueryChange`) triggers the `execute` function, which clears previous results and calls the **elastic service** (`src/app/services/elastic.service.ts`) `searchEntities` function.
5. In the `searchEntities` function, the **elastic query** (including filter options) is constructed, and then sent to all endpoints using the **api service** (`src/app/services/api.service.ts`) `postData` function.
	- Note that the endpoints data is configured in the `src/config/settings.ts` file, and retrieved through the **endpoint service** (`src/app/services/endpoint.service.ts`).
```js
{
  "query": {
    "bool": {
      "must": [
        {
          "simple_query_string": {
            "query": "Margaretha"
          }
        }
      ]
    }
  }
}
```
6. Based on the retrieved elastic results, the **search service** `results` variable is updated in the `_updateResultsFromSearchResponses` function.
7. In the **search component** (`src/app/components/views/search`), search result nodes are now rendered as `node` components (`src/app/components/node`, see also [Basic component structure](basic-component-structure)).

## Filtering
1. When searching (see the [Searching](#searching) section above), **filter counts** are retrieved in the **elastic service** (`src/app/services/elastic.service.ts`) `getFilterOptions` function. The function makes use of elastic's [aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations.html) functionality for each of the filter fields defined in `src/config/settings.ts` (see [Basic filtering](basic-filtering)).
```js
{
  "size": 0,
  "aggs": {
    "http://www w3 org/1999/02/22-rdf-syntax-ns#type": {
      "terms": {
        "field": "http://www w3 org/1999/02/22-rdf-syntax-ns#type.keyword",
        "min_doc_count": 1,
        "size": 30 // configured in src/config/config.ts
      },
      "aggs": {
        "field_hits": {
          "top_hits": {
            "size": 100, // configured in src/config/config.ts, max 100
            "_source": ""
          }
        }
      }
    },
    ...
  },
  "query": {
    "bool": {
      "must": [
        {
          "simple_query_string": {
            "query": "Margaretha"
          }
        }
      ]
    }
  }
}
```
2. Based on the elastic filter options results, in the **filter service** (`src/app/services/filter.service.ts`) `updateFilterOptionValues` function the filter fields are clustered using the **cluster service** (`src/app/services/cluster.service.ts`) `clusterFilterOptionValues` function.
3. After clustering, the filter options are saved in the **filter service** `options` variable.
4. In the **filter options** component (`src/app/components/filters/filter-options`), filter options are now rendered as **filter option** components (`src/app/components/filters/filter-options/filter-option`).
[[_Files/Pasted image 20240709163401.png]]
5. Clicking on a filter checkbox in the **filter option** component triggers the `onFilterToggle` function of the **filter service**, which updates its `enabled` variable.
6. In the **search service** (`src/app/services/search/search.service.ts`), a subscription to `enabled` filter changes (`initSearchOnFilterChange`) triggers the `execute` function, which performs a search query with the newly enabled filters (see the [Searching](#searching) section above).
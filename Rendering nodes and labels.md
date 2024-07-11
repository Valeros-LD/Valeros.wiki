Nodes are typically rendered using the `node-link` component (`components/node/node-link`). Basic usage:
```html
<app-node-link [url]="id" />
```

This is a "smart" component, in the sense that it **retrieves its own label** if no label is passed through the `label` input property.

To prevent excessive triple store label requests for each single rendered node, node label requests are **batched** and **locally cached** during the user's session.

## Label retrieval and caching
All node labels are retrieved from the `node-link` component's `cachedLabel` getter, through the **cache service** (`services/cache.service.ts`).

In the cache service, an **async loop** checks every X ms (X is configurable in `config/config.ts`) if there are new labels to retrieve in the `cacheQueuedLabelsInBatch` function.

All retrieved labels are stored in the service's `labels` dictionary object, and rendered by components such as `node-link`.


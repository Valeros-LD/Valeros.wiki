Whereas Angular **components** (see [Basic component structure](basic-component-structure)) mostly handle presentation and user interaction logic, **services** are typically used for implementing business logic, data manipulation, and sharing data between components.

Below an overview of the project's used services, which can be found in the `services` folder.
## API service
Handles sending POST and GET requests.

## Cache service
Handles caching of node labels. Retrieval of labels is handled through the Cache service by the [SPARQL service](#SPARQL-service).

## CDN service
Currently only handles `node-link` (see [Nodes and labels](rendering-nodes-and-labels)) CDN token parameters for RAZU.

**Every node link URL is processed through this service** in the `processURL` function.

> [!NOTE]
> This service mostly serves as a **starting point** to expand upon in various directions. Currently a (static) token is simply set as a query parameter, while no actual token management takes place. Because the project has no back-end, note that this token is **publicly available**, both in the project's source code as well as in the compiled javascript.

## Cluster service
Handles **clustering filter option values and types**. See [Clustering filter values](clustering-filter-values) and [Clustering types](clustering-types).

## Data service
Contains some utility functions for data processing. See  `helpers/util.helper.ts` for additional helper functions.

## Elastic service
Handles everything related to elastic search, including **query generation** and **executing search requests** through the [API service](#api-service).

## Endpoint service
Handles endpoint management. Though endpoints are configured in the `config/settings.ts` file (see [Adding or removing endpoints](adding-or-removing-endpoints)), this service handles logic such as **enabling or disabling certain endpoints**, or **retrieving specific endpoint data**.

## Node service
Handles everything related to **nodes** and **node data**. 

As an example, `enrichWithIncomingRelations` asynchronously retrieves incoming relations not retrieved by elastic through the [SPARQL service](#SPARQL-service), while `getObjValuesByDirection` is used to explicitly render incoming or outgoing relations in the `node-direction-table` (`components/node/node-render-components/node-table-view/node-table/node-direction-table`). 

## Render component service
(TODO)

## Search services
### Filter service
(TODO)

### Search service
(TODO)

### Search hits service
(TODO)

## Settings service
(TODO)

## SPARQL service
(TODO)

## View mode service
(TODO)
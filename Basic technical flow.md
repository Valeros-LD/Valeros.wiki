Below a description of the basic technical flow of the application.

1. The user enters a search query in the **search input component** (`src/app/components/search-input`).
2. On `(keyup.enter)` or on `(click)` of the search button, the component's `onSearch` function is triggered, which uses the Angular `router` to navigate away from the home introduction (`/home`) to `/` with the query as a query parameter (e.g., `https://view-a-LOD.com?q=Margaretha`).
3. Based on the route change, the **home intro** component (`src/app/components/home-intro`) is now hidden in the **search** component (`src/app/components/views/search`).
4. In the **search service** (`src/app/services/search/search.service.ts`), a subscription to route changes (`initSearchOnQueryChange`) triggers the `execute` function, which clears previous results and calls the **elastic service** (`src/app/services/elastic.service.ts`) `searchEntities` function.
5. In the `searchEntities` function, the **elastic query** (including filter options) is constructed, and then sent to all endpoints<sup>1</sup> using the **api service** (`src/app/services/api.service.ts`) `postData` function.

<sup>1</sup> *The endpoints data is configured in the `src/config/settings.ts` file, and retrieved through the **endpoint service** (`src/app/services/endpoint.service.ts`).*
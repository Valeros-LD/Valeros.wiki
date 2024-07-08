
> [!NOTE]  
> This prototype requires an **elastic endpoint** for initial search hits (which are then asynchronously enriched using federated SPARQL requests). Out-of-the-box support for search through alternative means (e.g., direct SPARQL requests, existing APIs, ...) is on the roadmap.

Add/remove elastic and SPARQL endpoints in `src/app/config/settings.ts` (under `endpoints`):
https://github.com/Simon-Dirks/view-a-LOD/blob/75e448f9de69d023e08355c4ede51fba30acc4b1/src/app/config/settings.ts#L28-L39

In your dataset or ontology, **some predicates might be more interesting for users to see than others.**
## Hiding predicates
As an example, in MDTO, you might want to hide the **mdto:checksum** field for end users. To do this , simply add the predicate to the **`alwaysHidePredicates`** field in the `src/app/config/settings.ts` file:
```js
alwaysHidePredicates: [  
  'http://www.nationaalarchief.nl/mdto#checksum',  
  'http://www.nationaalarchief.nl/mdto#waardering',
  ...
]
```
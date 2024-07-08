### Terminology
Each **filter option** (e.g., "license") can filter node results on pre-defined **fields** (e.g., "sdo:license"), looking at corresponding node **values** (e.g., "public domain").

![[Pasted image 20240708152111.png]]

### Adding/removing filter options
Add/remove filter options in `src/app/config/settings.ts` (under `filtering/filterOptions`):
```json
{
	...
	filtering: {  
	  showFilterPanel: true,  
	  minNumOfValuesForFilterOptionToAppear: 1,  
	  filterOptions: {  
	    type: {  
	      label: 'Soort',  
	      fieldIds: typePredicates,  
	      values: [],  
	      hideValueIds: [...hideFilterOptionValueIds],  
	    },  
	    parents: {  
	      label: 'Is onderdeel van',  
	      fieldIds: [  
	        ...parentPredicates,  
	        'https://hetutrechtsarchief.nl/def/isDescendentOf',  
	      ],  
	      values: [],  
	      hideValueIds: [...hideFilterOptionValueIds],  
	    },  
	    license: {  
	      label: 'Licentie',  
	      fieldIds: ['https://schema.org/license'],  
	      values: [],  
	    },  
	  },  
	},
	...
}
```

Note that the `values` field is retrieved automatically, and can remain empty in the settings file.
### Filter field IDs
The `fieldIds` value is used to consider multiple predicates for a single filter. 

As an example: the "Type" filter might refer to both the 'http://www.w3.org/1999/02/22-rdf-syntax-ns#type' and 'http://www.wikidata.org/entity/P31' node fields.

## Hiding filter values
The potential values for each filter are automatically retrieved using elastic in the `updateFilterOptionValues` function in the *Filter Service* (`src/app/services/search/filter.service.ts`), which is why the `values` field in the Settings file is empty by default.

If there are certain values you want to prevent from showing up, please add the IRIs in the `hideValueIds` field.

As an example, to hide mdto:ChecksumGegevens in the image below:
`hideValueIds: ['http://www.nationaalarchief.nl/mdto#ChecksumGegevens']`

![[Pasted image 20240708151218.png|300]]
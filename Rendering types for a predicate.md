![[_Files/Pasted image 20240709095119.png|400]]

If you want to **render certain objects as types**, e.g., for the **rdf:type** predicate, you can add a `node-type` entry to the `renderComponents/[RenderMode.ByPredicate]` field in `src/app/config/settings.ts`:
```javascript
[RenderMode.ByPredicate]: {  
	'http://www.w3.org/1999/02/22-rdf-syntax-ns#type': {  
	  componentId: 'node-type',  
	}
}
```

Type IDs are passed from `src/app/components/node/node-render-components/node-table-view/node-table/node-table-cell` to the `src/app/components/node/node-types` component.
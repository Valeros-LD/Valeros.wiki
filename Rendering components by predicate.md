By default, each triple's **predicate** and **object** are rendered in a **table cell** (`src/app/components/node/node-render-components/node-table-view/node-table/node-table-cell`) as **links** or **literals** (`src/app/components/node/node-link`).

![[Pasted image 20240708163650.png|500]]
Sometimes, however, you might want to render objects differently based on the corresponding predicate.
## Pre-defined components
Some useful render components are included out-of-the-box.
### Images
![[Pasted image 20240709094406.png|400]]

If you want to render certain objects as images, e.g., for the `foaf:depiction` predicate, you can add a `node-images` entry to the `renderComponents/[RenderMode.ByPredicate]` field in `src/app/config/settings.ts`:
```javascript
[RenderMode.ByPredicate]: {  
  'http://xmlns.com/foaf/0.1/depiction': {  
    componentId: 'node-images',  
  }
}
```

Unique image URLs are passed from `src/app/components/node/node-render-components/node-table-view/node-table/node-table-cell` to the `src/app/components/node/node-images` component.
### Types
![[Pasted image 20240709095119.png|400]]

If you want to render certain objects as types, e.g., for the `rdf:type` predicate, you can add a `node-type` entry to the `renderComponents/[RenderMode.ByPredicate]` field in `src/app/config/settings.ts`:
```javascript
[RenderMode.ByPredicate]: {  
	'http://www.w3.org/1999/02/22-rdf-syntax-ns#type': {  
	  componentId: 'node-type',  
	}
}
```

Type IDs are passed from `src/app/components/node/node-render-components/node-table-view/node-table/node-table-cell` to the `src/app/components/node/node-types` component.
### Hop link
Sometimes, the information you want to show to the user is not directly available on the root node, but instead one (or more) hops deeper.
#### Example
![[Pasted image 20240709100114.png|500]]

As an example, in MDTO, the `mdto:betrokkene` predicate refers to a `BetrokkeneGegevens` node, which refers to an `mdto:Actor` node that contains the actor's name.

To render the Actor's name instead of the `mdto:BetrokkeneGegevens` GUID, add a `hop-link` entry to the `renderComponents/[RenderMode.ByPredicate]` field in `src/app/config/settings.ts`:
```javascript
'http://www.nationaalarchief.nl/mdto#betrokkene': {  
  componentId: 'hop-link',  
  hopLinkSettings: {  
    preds: ['http://www.nationaalarchief.nl/mdto#Actor']
  },  
}
```

Note that to render nodes **more than one hop away** from the root node, you can simply add more predicates in the `preds` field in sequential order (see [Hop Image](#hop-image) below for an example).
#### Hiding hops
If you want **visually hide the hop from the user**, simply add a `showHops: false` parameter to the `hopLinkSettings`:
![[Pasted image 20240709101102.png|500]]
```js
hopLinkSettings: {  
	preds: ['http://www.nationaalarchief.nl/mdto#Actor'],
	showHops: false,
}
```

### Hop image
TODO

### Custom component example
TODO
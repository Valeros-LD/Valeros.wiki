By default, each triple's predicate and object are rendered in a table cell (`src/app/components/node/node-render-components/node-table-view/node-table/node-table-cell`) as links or literals (`src/app/components/node/node-link`).

![[Pasted image 20240708163650.png]]
Sometimes, however, you might want to render objects differently based on the corresponding predicate.

## Image example
As an example, you might want to render `foaf:depiction` objects as images. To do this, add an entry to the `renderComponents/[RenderMode.ByPredicate]` field in `src/app/config/settings.ts`:
```javascript
[RenderMode.ByPredicate]: {  
  'http://xmlns.com/foaf/0.1/depiction': {  
    componentId: 'node-images',  
  }
}
```

Note that the node-images component is a pre-defined component. Unique image URLs are passed from `src/app/components/node/node-render-components/node-table-view/node-table/node-table-cell` to the `src/app/components/node/node-images` component.

## Hop example
TODO

## Custom component example
TODO
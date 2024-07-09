![[_Files/Pasted image 20240709094406.png|400]]

If you want to **render certain objects as images**, e.g., for the **foaf:depiction** predicate, you can add a `node-images` entry to the `renderComponents/[RenderMode.ByPredicate]` field in `config/settings.ts`:
```javascript
[RenderMode.ByPredicate]: {  
  'http://xmlns.com/foaf/0.1/depiction': {  
    componentId: 'node-images',  
  }
}
```

Unique image URLs are passed from `components/node/node-render-components/node-table-view/node-table/node-table-cell` to the `components/node/node-images` component.
[[_Files/Pasted image 20240709094406.png|400]]

If you want to **render certain objects as files**, e.g., for the **foaf:depiction** predicate, you can add a `FileRendererComponent` entry to the `renderComponents/[RenderMode.ByPredicate]` field in `config/settings.ts`:
```javascript

[RenderMode.ByPredicate]: [ 
  {
    component: FileRendererComponent,
    predicates: ['http://xmlns.com/foaf/0.1/depiction']
  }
]
```
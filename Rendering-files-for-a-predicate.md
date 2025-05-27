[[_Files/Pasted image 20240709094406.png|400]]

If you want to **render certain objects as files**, e.g., for the **foaf:depiction** predicate, you can add a `FileRendererComponent` entry to the `renderComponents/[RenderMode.ByPredicate]` field in `config/settings.ts`:
```javascript

[RenderMode.ByPredicate]: [ 
  {
    component: FileRendererComponent,
    predicates: ['http://xmlns.com/foaf/0.1/depiction'],
    requiresExplicitRendering: true
  }
]
```

Note that **the `FileRendererComponent` automatically determines the best way to render the file**, e.g. by using the [Mirador](https://github.com/ProjectMirador/) (IIIF) viewer for images, converting a file to a PDF (e.g. through [Gotenberg](https://github.com/gotenberg/gotenberg)) and rendering using [PDF.js](https://github.com/mozilla/pdf.js/), or simply showing it as a download button.

> [!NOTE]  
> The `FileRendererComponent` is not a 'regular' predicate render component (see [Rendering custom components for a predicate](rendering-custom-components-for-a-predicate)), but used elsewhere throughout the codebase as well. Because of this, its input properties do not match the expected default data structure, which means we need to explicitly define how to pass data to the File Renderer in the `NodeTableCellComponent`, which is where all predicate render components are rendered by default. To show that this component requires explicit manual configuration, we use the `requiresExplicitRendering` field.

## Rendering files not directly available on the root node
Sometimes, the file you want to show to the user is **not directly available on the root node, but instead one (or more) hops away.**

To retrieve file data one (or more) hops away from the root node, please use the `hopLinkSettings` field:
```js
{
    component: FileRendererComponent,
    predicates: [
        'https://data.razu.nl/def/ldto/heeftRepresentatie',
        'https://data.razu.nl/def/ldto/isRepresentatieVan',
    ],
    hopLinkSettings: {
        preds: ['https://data.razu.nl/def/ldto/URLBestand'],
        showOriginalLink: false,
    },
    requiresExplicitRendering: true
}
```
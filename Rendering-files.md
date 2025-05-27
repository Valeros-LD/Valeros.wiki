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

> [!NOTE]  
> The `FileRendererComponent` is not a 'regular' predicate render component (see [Rendering custom components for a predicate](rendering-custom-components-for-a-predicate)), but used elsewhere throughout the codebase as well. Because of this, its input properties do not match the expected default data structure, which means we need to explicitly define how to pass data to the File Renderer in the `NodeTableCellComponent`, which is where all predicate render components are rendered by default. To show that this component requires explicit manual configuration, we use the `requiresExplicitRendering` field.


## File rendering in and outside table cells
By default, the `FileRendererComponent` has two main modes of rendering:
1. Rendering **inside a table cell**, where it renders a simple **download button** by default.
	[[_Files/Pasted image 20250527164303.png]]
2. Rendering the file in a **section next to the table**, where a **preview of the file** is shown, either by using the [Mirador](https://github.com/ProjectMirador/) IIIF viewer for images, or by first converting the file to a PDF (e.g. through [Gotenberg](https://github.com/gotenberg/gotenberg)) and then rendering it using [PDF.js](https://github.com/mozilla/pdf.js/). 
	[[_Files/Pasted image 20250527164425.png]]

Note that the component **automatically determines what file viewer to use** based on the file's file extension.

## Showing icons instead of file viewers
When browsing through search hits, instead of instantiating many different viewers (a big performance hit, and typically too small to be of real use anyways), we instead render **icons based on the file type**, as configured in `config/settings.ts`, in the `fileRenderingSettings` field:

[[_Files/Pasted image 20250527165156.png]]

## How to configure what is considered a file?
What is considered a 'file' predicate is configured in `config/settings.ts`:
1. In the **`predicateSettings`**, which defines what predicates to consider files, so the large preview section next to the table can be shown.
2. In the **`renderComponentsSettings`**, which generally defines what components to render for a given predicate. In this case we use the FileRendererComponent to display the download button in the table cell.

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
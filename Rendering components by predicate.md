By default, each triple's **predicate** and **object** are rendered in a **table cell** (`src/app/components/node/node-render-components/node-table-view/node-table/node-table-cell`) as **links** or **literals** (`src/app/components/node/node-link`).

![[_Files/Pasted image 20240708163650.png|500]]
Sometimes, however, you might want to render objects differently based on the corresponding predicate.
# Pre-defined components
Some useful render components are included out-of-the-box.
## Images
![[_Files/Pasted image 20240709094406.png|400]]

If you want to **render certain objects as images**, e.g., for the **foaf:depiction** predicate, you can add a `node-images` entry to the `renderComponents/[RenderMode.ByPredicate]` field in `src/app/config/settings.ts`:
```javascript
[RenderMode.ByPredicate]: {  
  'http://xmlns.com/foaf/0.1/depiction': {  
    componentId: 'node-images',  
  }
}
```

Unique image URLs are passed from `src/app/components/node/node-render-components/node-table-view/node-table/node-table-cell` to the `src/app/components/node/node-images` component.
## Types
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
## Hop link
Sometimes, the information you want to show to the user is **not directly available on the root node, but instead one (or more) hops deeper.**

To prevent the need for creating custom render components for all these cases, we include a "**hop link**" (`src/app/components/node/node-render-components/predicate-render-components/hop-components/hop-link`) component out-of-the-box.
### Example
![[_Files/Pasted image 20240709100114.png|500]]

As an example, in MDTO, the **mdto:betrokkene** predicate refers to a `BetrokkeneGegevens` node, which refers to an mdto:Actor node that contains the actor's name.

To render the Actor's name instead of the `mdto:BetrokkeneGegevens` GUID, add a **`hop-link`** entry to the `renderComponents/[RenderMode.ByPredicate]` field in `src/app/config/settings.ts`:
```javascript
'http://www.nationaalarchief.nl/mdto#betrokkene': {  
  componentId: 'hop-link',  
  hopLinkSettings: {  
    preds: ['http://www.nationaalarchief.nl/mdto#Actor']
  },  
}
```

Note that to render nodes **more than one hop away** from the root node, you can simply add more predicates in the `preds` field in sequential order (see [Hop Image](#hop-image) below for an example).
### Hiding hops
If you want **visually hide the hop from the user**, simply add a `showHops: false` parameter to the `hopLinkSettings`:
![[_Files/Pasted image 20240709101102.png|500]]
```js
hopLinkSettings: {  
	preds: ['http://www.nationaalarchief.nl/mdto#Actor'],
	showHops: false,
}
```

## Hop image
![[_Files/Pasted image 20240709102641.png|500]]
In a similar way to the [Hop Link](#hop-link) section above, at times **image information is only available one or more hops away from the root node.**
### Example
As an example, in MDTO, the **mdto:heeftRepresentatie** predicate typically refers to a mdto:Object node, then to an mdto:IdentificatieGegevens, then to an mdto:IdentificatieKenmerk node, which contains the file URL in the mdto:URLBestand field.

To render this as an image, add a **`hop-image`** entry to the `renderComponents/[RenderMode.ByPredicate]` field in `src/app/config/settings.ts`:
```js
'http://www.nationaalarchief.nl/mdto#heeftRepresentatie': {  
  componentId: 'hop-image',  
  hopLinkSettings: {  
    preds: [  
      'http://www.nationaalarchief.nl/mdto#identificatie',  
      'http://www.nationaalarchief.nl/mdto#identificatieKenmerk',  
      'http://www.nationaalarchief.nl/mdto#URLBestand',  
    ],  
  },  
},
```

For `hop-image` components, unlike `hop-link` components, the hops are **visually not shown to the user**.
### Showing the original link in addition the image
If you want **visually show the original node link** next to the image, simply add a `showOriginalLink: true` parameter to the `hopLinkSettings`.

'original' in this case refers to the **first node referred to from the root node** (in the example above the object of the `mdto:heeftRepresentatie` predicate).

```js
hopLinkSettings: {  
  preds: [  
    'http://www.nationaalarchief.nl/mdto#identificatie',  
    'http://www.nationaalarchief.nl/mdto#identificatieKenmerk',  
    'http://www.nationaalarchief.nl/mdto#URLBestand',  
  ],
  showOriginalLink: true
},
```

![[_Files/Pasted image 20240709102602.png]]


# Custom components
TODO
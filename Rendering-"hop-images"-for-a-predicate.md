
[[_Files/Pasted image 20240709102641.png|500]]
In a similar way to the [Hop Link](#hop-link) section above, at times **image information is only available one or more hops away from the root node.**

> [!NOTE]  
> For `hop-image` components, unlike `hop-link` components, the hops are **visually not shown to the user**.

### Example
As an example, in [MDTO](https://www.nationaalarchief.nl/archiveren/mdto), the **mdto:heeftRepresentatie** predicate typically refers to a mdto:Object node, then to an mdto:IdentificatieGegevens, then to an mdto:IdentificatieKenmerk node, which contains the file URL in the mdto:URLBestand field.

To render this as an image, add a **`hop-image`** entry to the `renderComponents/[RenderMode.ByPredicate]` field in `config/settings.ts`:
```js
{  
  component: HopImageComponent,
  predicates: ['http://www.nationaalarchief.nl/mdto#heeftRepresentatie']
  hopLinkSettings: {  
    preds: [  
      'http://www.nationaalarchief.nl/mdto#identificatie',  
      'http://www.nationaalarchief.nl/mdto#identificatieKenmerk',  
      'http://www.nationaalarchief.nl/mdto#URLBestand',  
    ],  
  },  
}
```

### Showing the original link in addition to the image
If you want **show the original node link** next to the image, simply add a `showOriginalLink: true` parameter to the `hopLinkSettings`.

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

[[_Files/Pasted image 20240709102602.png]]


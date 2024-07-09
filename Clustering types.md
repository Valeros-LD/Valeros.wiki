If you notice that **multiple type IRIs refer to the same (or a similar) thing**, you might want to **cluster types**.

> [!WARNING]  
> A clustered type refers to multiple IRIs, which means that hyperlinking functionality is automatically removed for clustered types.
## Example
In the Records in Contexts-Ontology (RiC-O), it might not add much to the user experience to show the rico:RecordSet and ric-rst:File as separate types. To show both as a single, clustered type, add an entry to the `clustering/types` field in `src/app/config/settings.ts`.

```javascript
clustering: {  
  types: {  
    recordSet: {  
      label: 'RecordSet',  
      valueIds: [  
        'https://www.ica.org/standards/RiC/ontology#RecordSet',  
        'https://www.ica.org/standards/RiC/vocabularies/recordSetTypes#File',  
      ],  
    },  
}
```
![[_Files/Pasted image 20240708160131.png]]

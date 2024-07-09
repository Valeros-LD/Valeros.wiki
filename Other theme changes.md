If you want more control over **global styling of the viewer**, besides [changing colors](changing-colors) and [updating the font](updating-the-font), feel free to add custom CSS to `src/theme.scss`.

Note that generally speaking, since this project uses [Tailwind CSS](https://tailwindcss.com/), it is preferred to make use of Tailwind's **@apply directives** rather than writing custom CSS, though both will work identically.
```scss
// ✅ Making use of Tailwind's @apply directives
.clickable {  
	@apply underline decoration-slate-300 cursor-pointer;  
}
```

```scss
// ❌ Using plain CSS
.clickable {
	text-decoration-line: underline;
	text-decoration-color: #cbd5e1;
	cursor: pointer;
}
```
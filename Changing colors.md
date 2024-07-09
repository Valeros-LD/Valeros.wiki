This project uses **[Tailwind CSS](https://tailwindcss.com/)** with **[daisyUI](https://daisyui.com/)** as a **component library**.

By default, it uses a tweaked version of daisyUI's **"light" theme**.

## To change colors
> [!TIP]  
> To learn more about **daisyUI's theme configuration options**, check their [themes documentation](https://daisyui.com/docs/themes/) and [theme generator](https://daisyui.com/theme-generator/).

Configure used colors `tailwind.config.js`:
```js
daisyui: {  
  themes: [  
    {  
      main: {  
        ...require("daisyui/src/theming/themes")["light"],  
        primary: "#FF5D63",  
        "primary-content": "white",  
        neutral: "#393939",  
        accent: "#ffa0a3", // Used for highlighting search results  
        background: "#FBEBE4",  
        "--rounded-box": "0rem",  
        "--rounded-btn": "0rem",  
        "--rounded-badge": "0rem",  
      },  
    },  
  ],  
},
```

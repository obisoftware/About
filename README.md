# Accessible UI Patterns

Three small components that show how I write **clean code**, **semantic HTML**, **accessible interfaces** and **keyboard-friendly** interactions, using plain HTML, CSS and JavaScript with no dependencies.

## What is inside

| Pattern | What it demonstrates |
| --- | --- |
| Accordion | Real `<button>` headers, `aria-expanded` / `aria-controls`, arrow, Home and End key navigation |
| Modal dialog | Native `<dialog>`: focus trap, Esc to close, focus returns to the opener |
| Validated form | Visible labels, `aria-describedby` hints, `aria-invalid`, error summary that receives focus, live status message |

## Good practice shown

- Landmarks (`header`, `nav`, `main`, `footer`) and one logical heading order
- Skip link and visible focus ring on every interactive element
- Colour tokens with light and dark mode, and reduced-motion support
- Separate `index.html`, `styles.css` and `script.js`
- JavaScript in small single-purpose functions, in strict mode, with no globals

## Try it

Open `index.html` in a browser and use only your keyboard: `Tab`, `Shift+Tab`, `Enter`, `Space`, arrow keys and `Esc`. Then try it with a screen reader such as NVDA or VoiceOver.
<br><br>
Live demo (after enabling GitHub Pages):  |  [Try Live Demo ](obisoftware.github.io/accessible-ui-demo)  | [ Check Source Code](github.com/obisoftware/accessible-ui-demo)
<br><br>
Live demo (after enabling GitHub Pages):  |  [Try Live Demo ](obisoftware.github.io/accessible-ui-demo)  | [ Check Source Code](github.com/obisoftware/accessible-ui-demo)
<br><br>
## Author

Joseph Anayo Obinna | [github.com/obisoftware](https://github.com/obisoftware) | josephanayo@gmail.com

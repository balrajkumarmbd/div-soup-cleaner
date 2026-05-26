# div-soup-cleaner 🥣

AI tools like Copilot and Cursor are great, but they are terrible at semantic HTML. They just wrap everything in `<div class="...">` infinitely until your codebase looks like alphabet soup.

div-soup-cleaner is a local CLI that scans an AI-generated React/HTML file and intelligently refactors those meaningless divs into semantic HTML5 (`<main>`, `<section>`, `<article>`, `<nav>`, etc.) based on their context and class names.

### why this exists
because screen readers hate div soup, and your senior engineers are getting review-fatigue fixing your AI's garbage code.

### how to use it
```bash
# install globally
npm install -g div-soup-cleaner

# clean a file (it will overwrite the file with the clean version)
div-soup-cleaner clean ./src/components/Hero.tsx
```

### features
- **semantic upgrades:** it actually understands what a "header" or a "card" is, and changes the tag.
- **preserves props:** keeps all your Tailwind classes, `onClick` handlers, and React props perfectly intact.
- **fast:** it uses local logic combined with LLM parsing to instantly clean the file.

mit license. stop writing bad html.

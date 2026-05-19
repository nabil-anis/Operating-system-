# GRIDLOCK — Smart City Deadlock Visualizer

An interactive OS concepts project visualizing deadlocks through a Smart City lens.

---

## Deploy to Vercel

1. Push this folder to a GitHub repo
2. Go to vercel.com → New Project → Import your repo
3. Framework: **Other** (it's a plain HTML site)
4. Build command: leave blank
5. Output directory: leave blank (or set to `.`)
6. Click Deploy

The `vercel.json` handles all page routing automatically.

---

## Project Structure

```
gridlock/
├── index.html      ← entire site (HTML + CSS + JS)
├── vercel.json     ← Vercel SPA routing config
└── README.md       ← this file
```

---

## Adding Your Presentation

Open `index.html` and find this comment:

```html
<div class="pres-placeholder" id="presPlaceholder">
```

Replace that entire `<div>` with your iframe embed:

**Google Slides:**
File → Share → Publish to web → Embed → Copy iframe

```html
<iframe src="YOUR_GOOGLE_SLIDES_EMBED_URL"
  width="100%" height="500"
  frameborder="0" allowfullscreen="true"
  mozallowfullscreen="true" webkitallowfullscreen="true">
</iframe>
```

**PowerPoint Online:**
Share → Embed → Copy the iframe code and paste it in.

---

## Editing UI in AntiGravity

When prompting AntiGravity to edit this site, use these anchor phrases
so it knows exactly what to target without breaking the working JS logic:

### Color changes
```
In the :root block, change --cyan to [your color].
Do not touch any JavaScript or canvas drawing functions.
```

### Font changes
```
Replace the Google Fonts import URL with [new font].
Update font-family in body{} and .logo{} only.
Do not touch any other styles or scripts.
```

### Hero text changes
```
Find the .hero h1 block. Change line1 to "[text]" and line2 to "[text]".
Do not modify any other HTML or JS.
```

### Adding a new nav page
```
1. Add a <button class="nav-btn" data-page="newpage" onclick="showPage('newpage')">
   Label</button> inside the <div class="nav-links"> block.
2. Add <div class="page" id="page-newpage"> ... </div> after the last .page div.
3. Do not modify the showPage() function or any existing pages.
```

### Card / section edits
```
Find the .conditions-grid section. Edit only the text inside .cond-card elements.
Do not change class names, JS, or canvas code.
```

### Background / glow color
```
In body::before, change the rgba color values in background-image.
In :root, update --border to rgba([r],[g],[b], 0.15).
Do not touch JS.
```

---

## Pages

| Page | Route | Description |
|------|-------|-------------|
| Home | `#home` | Hero, city SVG, 4 Coffman conditions |
| Simulator | `#simulator` | Live deadlock animation, 3 scenarios |
| Detect & Fix | `#rag` | RAG builder, Banker's Algorithm |
| Learn | `#learn` | Full OS theory reference |
| Presentation | `#presentation` | PPT embed placeholder |

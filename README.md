# attosecond.eu community tools portal

Static landing page for **attosecond.eu**.

The first listed tool is **FibDisp** at:

- https://fibdisp.attosecond.eu/
- documentation: https://fibdisp.attosecond.eu/about.html

## Files

- `index.html` — portal homepage (animated attosecond-pulse hero)
- `contribute.html` — how to add a tool to the portal
- `resources.html` — background concepts, data formats, teaching notes
- `styles.css` — responsive styling, shared across all pages
- `CNAME` — GitHub Pages custom domain (`attosecond.eu`)
- `.nojekyll` — serve the static files directly

## Local preview

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

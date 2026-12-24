# The Loud Lounge — website

Website for The Loud Lounge Herbal Dispensary, Bang Po Beach, Koh Samui.

A single-page site with no build step: open `index.html` in a browser, or serve the folder with any static web server.

- `index.html` — the whole site (pages, menu, basket, prescription form, 5 languages)
- `media/` — photos and videos
- `stock.json` — stock levels shown on the menu
- `stock-map.json` — which till (FlowAccount) products feed each menu item

To preview locally:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

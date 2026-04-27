# Louise

Static website for Louise, a solo harpist.

## Project

A simple, static site — no build step required. Open `index.html` in a browser, or serve the folder with any static file server.

## Local preview

```bash
# Python 3
python3 -m http.server 8000

# or Node
npx serve .
```

Then visit http://localhost:8000.

## Structure

```
Louise/
├── index.html      # entry page
├── assets/         # images, audio, fonts
└── styles/         # CSS
```

## Deployment

The site is intended to be deployed via GitHub Pages from the `main` branch.

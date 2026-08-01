# WebTools

A fast, private, offline-ready collection of everyday developer utilities. Everything runs locally in the browser—no account, server, tracking, or build step required.

## Tools

- JSON formatter and minifier
- UUID v4 generator
- Base64 encoder and decoder
- URL encoder and decoder
- Regular expression tester
- SHA-256 hash generator
- Unix timestamp converter
- Secure password generator

## Features

- Responsive dark/light interface
- Keyboard shortcuts (`/`, `T`, `Ctrl + Enter`)
- Installable Progressive Web App
- Offline support through a service worker
- Zero dependencies and no data collection

## Run locally

Open `index.html` directly, or serve the folder with any static server:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Deploy to GitHub Pages

1. Create a new GitHub repository.
2. Upload these files and push them to the `main` branch.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose `main` and `/ (root)`, then save.

## License

MIT

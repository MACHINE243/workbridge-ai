# WorkBridge AI — Complete Website Package

This package contains the WorkBridge AI responsive website, the uploaded brand artwork used as the website icon, and supporting images for a more attractive interface.

## Files
- `index.html` — website pages and workspace structure
- `styles.css` — responsive styling and visual layout
- `app.js` — navigation, checklist, invoice and assistant interactions
- `assets/favicon.png` — square website/app icon created from your uploaded WorkBridge AI logo
- `assets/workbridge-logo.png` — original uploaded full logo
- `assets/01-Landing-Page.png` through `assets/05-Multilingual-Legal-Assistant.png` — visual previews used in the website
- `manifest.webmanifest` — app identity and icon settings
- `netlify.toml`, `package.json` — Netlify deployment configuration

## Publish on Netlify
1. Extract this ZIP file.
2. Upload the contents of the extracted `WorkBridgeAI-Website-Complete` folder to your GitHub repository (not the ZIP itself).
3. In Netlify, choose **Add new project → Import an existing project**.
4. Connect GitHub and select the repository.
5. Set the build command to `npm run build` and publish directory to `.`.
6. Deploy, then open the public site and check the browser tab icon.

## Important
The app stores checklists and invoices in the current browser on the current device. It is a preparation and educational tool, not legal, immigration, tax or financial advice. The assistant's built-in responses work without an API key; live AI responses require the optional Netlify Function and a securely configured server-side API key.

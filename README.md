# Leon's Building Project Construction - Local Run Guide

Your site files are ready. The main file is `index.html`.

## Quickest way (no server)
- Double-click `index.html` to open it in your browser.
- Everything (Tailwind CDN, Font Awesome, images) loads via CDNs, so it should work fine.

## Optional: Run with a local server
Using a local server helps with navigation and is closer to production.

### Option A: PowerShell (no installs)
- Open PowerShell in this folder.
- Run a simple static file server with .NET:
  ```powershell
  dotnet tool update -g dotnet-serve
  dotnet-serve -o -p 5500
  ```
  Then open http://localhost:5500

### Option B: Python (if installed)
- Open PowerShell in this folder and run:
  ```powershell
  python -m http.server 5500
  ```
  Then open http://localhost:5500

### Option C: VS Code Live Server (GUI)
- Install the "Live Server" extension.
- Right-click `index.html` → "Open with Live Server".

## File structure
- `index.html` – Your site (navigation, hero, services, projects, gallery, contact form with WhatsApp integration).

## Notes
- The contact form opens WhatsApp with a prefilled message to +27 73 302 6841.
- To change the WhatsApp number, edit the two `wa.me/27733026841` links in `index.html`.
- To change images, replace the `src` URLs in the `<img>` tags.

If you want me to add a deploy button (Netlify/Vercel) or a custom domain setup guide, say the word and I’ll add it. 

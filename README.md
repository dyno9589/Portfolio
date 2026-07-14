# Dinesh Prajapati — Portfolio

A React + Vite single-page portfolio site. Built with plain CSS (no Tailwind config needed) and `lucide-react` icons.

## Run locally

```bash
npm install
npm run dev
```

Then open the printed local URL (usually http://localhost:5173).

## Deploy for free

### Option A — Vercel (recommended, easiest)
1. Create a free account at https://vercel.com (sign in with GitHub).
2. Push this folder to a new GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In Vercel, click **New Project**, import that repo, and click **Deploy**.
   Vercel auto-detects Vite — no config needed. You'll get a live URL like
   `https://your-repo.vercel.app` in about a minute.

### Option B — Netlify
1. Run `npm run build` to produce a `dist/` folder.
2. Go to https://app.netlify.com/drop and drag the `dist/` folder into the page.
3. You'll instantly get a live URL. (You can also connect your GitHub repo
   in Netlify for automatic redeploys on every push, same as Vercel.)

### Option C — GitHub Pages
1. Install the gh-pages helper: `npm install -D gh-pages`
2. Add to `package.json`:
   ```json
   "homepage": "https://<your-username>.github.io/<repo-name>",
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d dist"
   }
   ```
3. Run `npm run deploy`. Your site will be live at the `homepage` URL above
   (enable Pages in the repo's Settings → Pages if it doesn't appear right away).

## Custom domain (optional, still free-to-cheap)
Once deployed on Vercel or Netlify, you can attach your own domain
(e.g. `dineshprajapati.dev`) for free in the project's domain settings —
you only pay for the domain registration itself (~$10-15/year from a
registrar like Namecheap or Porkbun).

## Editing content
All resume content lives in `src/App.jsx` — name, contact info, skills,
experience bullets, education, and certifications are plain JS
arrays/strings near the top of the component, easy to update.
# Portfolio

# Shereen Moussa — Portfolio

Static portfolio site. One HTML file + images folder. No build step, no dependencies except Google Fonts (loads from Google's CDN forever, free).

## Deploy in 5 minutes

**Option 1 — GitHub Pages (free, forever)**
1. Create a GitHub account if you don't have one
2. Create a new repo named `yourusername.github.io` (replace `yourusername`)
3. Upload every file and folder from this folder (keep the structure)
4. Go to Settings → Pages → Source: main branch
5. Your site lives at `https://yourusername.github.io`

**Option 2 — Netlify (easiest, free)**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag this entire folder onto the page
3. Instant URL like `https://brave-curie-abc123.netlify.app`
4. (Optional) connect a custom domain in Site Settings

**Option 3 — Vercel or Cloudflare Pages**
Same idea — drag the folder, get a URL.

## Custom domain (e.g. shereenmoussa.com)

- Buy the domain at Namecheap, Porkbun, or Google Domains (~$12/year)
- Point its DNS at your host (GitHub / Netlify both have one-click guides)

## Structure

```
portfolio/
├── index.html           ← the whole page
└── images/
    ├── hero_portrait.jpg
    ├── hero_face.jpg
    ├── hero_face_small.jpg
    ├── speaking/        (talk flyers + stage photo)
    ├── judging/         (certificates + jury graphics)
    ├── awards/          (certificates + trophy)
    ├── feature/         (WTM features)
    └── certs/           (badges)
```

## To edit

Open `index.html` in any text editor (VS Code, Sublime, even Notepad).

**Common edits:**
- Change LinkedIn URL → search for `linkedin.com/in/shereenmoussa` and replace
- Add/remove projects → find `data-modal=` in the HTML and edit the matching entry in `projectModals` in the JS
- Change chatbot answers → scroll to bottom, find the `answers` object in the script
- Swap a photo → drop a new file in the right folder with the same filename, or change the `src="images/..."` in the HTML
- Change colors → top of the `<style>` block, edit the `--bg`, `--ink`, `--accent` values

## Swap in personal photos for the "Journey" section

The journey polaroid wall uses your certificates and stage photos as milestones. If you want to add personal photos (Cairo days, NYU graduation, early PepsiCo office), drop them in `images/awards/` or create a new `images/journey/` folder and update the `src="..."` in the `<div class="polaroids">` block of `index.html`.

## That's it. No backend, no database, no auth. It works forever on any static host.

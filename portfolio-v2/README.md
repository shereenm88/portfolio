# Portfolio

Static portfolio site. One HTML file + images folder. No build step, no dependencies except Google Fonts (loads from Google's CDN forever, free).

## Deploy in 5 minutes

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

# ION Orchard Dine Directory

A Marvel-themed, filterable food directory for ION Orchard, created by Jack.

Single-page static site — no build step, no dependencies, no backend.

## Project structure

```
.
├── index.html      # Entry point — the entire app (HTML + CSS + JS)
├── vercel.json     # Vercel static-site config (clean URLs)
├── .gitignore
└── README.md
```

The only external resource is the Google Fonts stylesheet (Anton, Archivo Black,
Inter), loaded over HTTPS from `fonts.googleapis.com`. Everything else
(icons, styles, filtering logic, store data) is inlined in `index.html`, so
there are no relative asset paths to break.

## Deploy: GitHub → Vercel

1. Create a new GitHub repository and push this folder's contents to it:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: ION Orchard dine directory"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. Go to [vercel.com/new](https://vercel.com/new) and import the GitHub repo.
3. Vercel auto-detects it as a static project (no framework, no build
   command needed). Leave the defaults:
   - **Framework preset:** Other
   - **Build command:** (none)
   - **Output directory:** `.`
4. Click **Deploy**. Your site will be live at `https://<project>.vercel.app`.

Any future push to `main` will trigger an automatic redeploy.

## Editing the store data

Open `index.html` and find the `stores` array inside the `<script>` tag near
the bottom of the file. Each entry is a plain JS object:

```js
{ name: "PUTIEN", unit: "#04-19", level: "Level 4", cuisine: "Chinese", price: 3, rating: 4.4, reviews: 3200, phone: "+6562383988" }
```

`level` drives the Level filter dropdown, so keep it consistent across
entries on the same floor (e.g. always `"Basement 4"`, not a mix of
`"B4"` and `"Basement 4"`).

Add, remove, or edit entries to update the directory — no other file needs
to change. Ratings, review counts, and most phone numbers currently
in this file are sample/placeholder values; replace them with verified
figures before treating this as a production listing.

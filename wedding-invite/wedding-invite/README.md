# Amitha & Rahul — Save the Date

A single-page wedding invitation site, styled to match your floral save-the-date
design (cream, gold, wine-red, olive), built as a plain static site — no build
step required.

## What's inside
```
wedding-invite/
├── public/
│   ├── index.html     ← the entire site (HTML + CSS + JS)
│   └── couple.jpg      ← your photo, cropped from the uploaded design
└── vercel.json          ← tells Vercel to serve /public as-is
```

## Edit the content
Everything (names, date, temple, venue) lives in plain text inside
`public/index.html` — search for these and change as needed:
- `Amitha`, `Rahul` — appears in the hero, photo section, and closing
- `August 23 · 10:30 AM` and `Muhurtham 9:00 AM` — ceremony time
- `Sree Subramania Swami Temple, Kozhukkully` — ceremony location + its Google Maps link
- `Madhava Mandiram Auditorium` / `Nadathara, Thrissur` — venue + its Google Maps link
- To swap the photo, replace `public/couple.jpg` with a new image of the same name (or update the `src="couple.jpg"` in index.html)

## Deploy to Vercel

**Option A — Vercel CLI (fastest)**
1. Install the CLI once: `npm install -g vercel`
2. From inside this `wedding-invite` folder, run:
   ```
   vercel
   ```
3. Follow the prompts (log in / create a project). Vercel auto-detects the
   `public` folder as a static site — no framework preset needed.
4. Run `vercel --prod` to publish it to your final URL.

**Option B — GitHub + Vercel dashboard**
1. Push this folder to a new GitHub repo.
2. Go to https://vercel.com/new, import that repo.
3. Framework preset: choose **Other** (or leave as detected — it's a static site).
4. Leave build command empty and set the output directory to `public`.
5. Click **Deploy**.

Either way, you'll get a live `*.vercel.app` link you can share (and later
attach a custom domain to, if you want, under Project → Settings → Domains).

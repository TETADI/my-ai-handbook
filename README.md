# The Enterprise AI Architecture Handbook

A single-page editorial landing site that presents a complete, end-to-end blueprint for designing, deploying, scaling, and governing enterprise-grade AI Assistants and Agents — covering all 16 chapters from discovery to production.

Built as a single static `index.html` file. **No build step. No dependencies. No framework.** Drop it on any static host.

---

## What's in the box

| File | Purpose |
|---|---|
| `index.html` | The entire site — HTML + embedded CSS + minimal JS |
| `vercel.json` | Optional Vercel config (clean URLs, cache headers) |
| `README.md` | This file |

---

## Local preview

Just open `index.html` in any browser. No server required.

For a slightly nicer preview with proper MIME types:

```bash
# Python (built-in)
python3 -m http.server 8000

# Node
npx serve .
```

Then visit `http://localhost:8000`.

---

## Deploy to Vercel — three ways, all free

### Option A — Dashboard (easiest, ~90 seconds)

1. Push these files to a new GitHub / GitLab / Bitbucket repo:
   ```bash
   git init
   git add .
   git commit -m "feat: enterprise AI handbook"
   git branch -M main
   git remote add origin https://github.com/<your-username>/ai-handbook.git
   git push -u origin main
   ```
2. Go to **[vercel.com/new](https://vercel.com/new)** and click **Import Project**.
3. Select your repo. Vercel auto-detects it as a static site — no build settings needed.
4. Click **Deploy**. You'll get a live URL like `ai-handbook-xyz.vercel.app` in seconds.

### Option B — Vercel CLI (fastest if you have a terminal)

```bash
# Install once
npm i -g vercel

# From inside the project folder
vercel --prod
```

Follow the prompts. First deploy creates the project; subsequent runs update it.

### Option C — Drag and drop

1. Visit **[vercel.com/new](https://vercel.com/new)**.
2. Drag the entire project folder onto the page.
3. Click Deploy.

---

## Custom domain (optional, free)

1. In your Vercel dashboard → **Project → Settings → Domains**.
2. Add your domain (e.g. `handbook.example.com`).
3. Vercel shows you the DNS records to add at your registrar.
4. Wait a few minutes for DNS + automatic HTTPS via Let's Encrypt.

---

## Editing content

Everything is in one file: `index.html`.

### Adding your photo

1. Save your photo as **`portrait.jpg`** (square crop works best — at least 400×400 px).
2. Place it in the same folder as `index.html` (the project root).
3. Commit and push:
   ```bash
   git add portrait.jpg
   git commit -m "add portrait"
   git push
   ```

That's it. Vercel auto-redeploys, and your photo replaces the "TT" initials avatar.

> If you'd rather use `.png` or a different filename, edit the `<img src="./portrait.jpg" ...>` line in `index.html` (search for `byline-portrait`). Until a photo is present, the page falls back automatically to the styled "TT" initials — so you can deploy now and add the photo later.

### Other edits

- **Chapters** — search for `<!-- ═══` section headers, e.g. `CH. 5 — RAG`.
- **Colors / fonts** — at the top of the `<style>` block, in `:root { ... }`.
- **Hero text** — search for `<header class="hero">`.
- **Case studies** — search for `case-grid`.
- **Checklists** — search for `checklist-grid`.

After editing, redeploy — every `git push` to `main` triggers a Vercel rebuild automatically (Option A) or run `vercel --prod` again (Option B).

---

## Free tier limits (more than enough)

Vercel Hobby plan covers everything you need for this:

- 100 GB bandwidth / month
- Unlimited static deploys
- Free `*.vercel.app` subdomain
- Free HTTPS
- Custom domains

A single static page like this typically uses < 1 MB per pageview, so you can serve 100,000+ visitors per month for free.

---

## Other free hosts (works without changes)

This site is just static files, so it deploys identically to:

- **Netlify** — drag-and-drop or `netlify deploy --prod`
- **Cloudflare Pages** — connect repo, no build command
- **GitHub Pages** — push to `gh-pages` branch
- **Render** — connect repo, "Static Site"
- **Surge.sh** — `npx surge`

---

## License

The code is yours to use, modify, and ship. The blueprint content is original technical guidance written for engineers building real systems.

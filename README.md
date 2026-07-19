# Quest — Security Analyst Portfolio

A single-file, dark/terminal-themed portfolio site. No build step, no
dependencies to install — it's one `index.html` with everything inlined,
which makes it a perfect fit for GitHub Pages.

## Files

- `index.html` — the entire site (structure, styling, and a small typing
  animation script are all inline in this one file).

## 1. Replace the placeholder content

Search the file for `PLACEHOLDER` (Ctrl+F / Cmd+F) — every spot that needs
real content is marked, including:

- Hero tagline (the short bio under "Security Analyst")
- About section — background/story paragraph and the `status.txt` block
  (location, current focus, availability)
- Skills — the four skill cards (swap in your real, verified skills)
- Projects — four placeholder project cards (title, description, and the
  `#` links should point to real GitHub repos / writeups)
- Certifications — dates and status for each cert, add/remove as needed
- Contact section — email, GitHub username, and LinkedIn URL
- `resume.pdf` link in the hero — either add a real `resume.pdf` file next
  to `index.html`, or point it at wherever you host your résumé

## 2. Preview locally

Just open `index.html` directly in a browser — no server required. Or, for
a local dev server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 3. Deploy to GitHub Pages

**Option A — personal site at `yourusername.github.io`:**

1. Create a new GitHub repo named exactly `yourusername.github.io`
   (replace `yourusername` with your actual GitHub username).
2. Push these files to the `main` branch:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/yourusername/yourusername.github.io.git
   git push -u origin main
   ```
3. Your site will automatically be live at `https://yourusername.github.io`
   within a minute or two — no extra settings needed for this repo naming
   pattern.

**Option B — project site at `yourusername.github.io/portfolio`:**

1. Create a repo with any name (e.g. `portfolio`).
2. Push the same files to `main` as above, using that repo's URL.
3. Go to the repo's **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`,
   branch `main`, folder `/ (root)`. Save.
5. Your site will be live at `https://yourusername.github.io/portfolio`
   within a minute or two.

## 4. Custom domain (optional)

If you own a domain, add a `CNAME` file (just the domain name, e.g.
`quest.dev`, no other content) to the repo root, then point your domain's
DNS at GitHub Pages per
[GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## 5. Updating the site later

Edit `index.html`, commit, and push — GitHub Pages redeploys automatically:

```bash
git add index.html
git commit -m "Update projects"
git push
```

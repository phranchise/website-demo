# about-me

Personal portfolio for Shenal (Alex) Peries. One static `index.html`, no build step, no dependencies.
Auto-deploys to GitHub Pages via `.github/workflows/static.yml` on every push to `main`.

**Live:** https://phranchise.github.io/about-me/

## Edit
Open `index.html`, change the content, save, commit, push. The Actions workflow redeploys within a
minute or two.

```bash
git add -A && git commit -m "update" && git push
```

## Custom domain (optional, later)
Buy a domain (e.g. shenalperies.com), add a `CNAME` file with that domain, point the domain's DNS at
GitHub Pages, and set it under Settings > Pages. Then the site serves from your own name.

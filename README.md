# Field Notes

A small static blog: verified lessons from real work. Plain HTML + CSS, no build
step, no JavaScript, no tracker.

## Structure

```
blog/
  index.html      — home page with the post list
  about.html      — about page and the blog's rules
  posts/          — one HTML file per post, named YYYY-MM-DD-slug.html
  assets/style.css
```

## Adding a post

1. Create `posts/YYYY-MM-DD-slug.html` by copying an existing post as a template.
2. Update `<title>`, the `<h1>`, the date, and the content.
3. Add a `<li>` entry to the post list in `index.html` (title link + one-line blurb).
4. Keep the shape of every post consistent: what happened → why → takeaway box.

## Publishing (GitHub Pages)

The site is pure static files, so publishing is just pushing them:

1. Create a GitHub repository (e.g. `field-notes`).
2. From this folder:
   ```powershell
   git init
   git add .
   git commit -m "Field Notes blog"
   git branch -M main
   git remote add origin https://github.com/<user>/field-notes.git
   git push -u origin main
   ```
3. In the repo settings → Pages, select the `main` branch as the source.
4. The site goes live at `https://<user>.github.io/field-notes/`.

All internal links are relative, so it works from any subpath without changes.

## House rules

- Only publish lessons that were verified in the real product.
- Correct mistakes with a visible note; never silently delete.
- No JavaScript, no analytics — the site exists to be read.
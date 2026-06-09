# Incertolab

Blog for entrepreneurs who build in the real world.

**Live:** https://incertolab.github.io

---

## Deploy to GitHub Pages

### First time

1. Create a new repository at `github.com/new` named exactly `incertolab.github.io`
2. Push this folder to that repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/incertolab/incertolab.github.io.git
   git push -u origin main
   ```
3. In the repository settings → Pages → Source: select **GitHub Actions**
4. The site deploys automatically on every push to `main`

### Adding an essay

Create a file in `_posts/` named `YYYY-MM-DD-your-title.md`:

```markdown
---
layout: post
title: "Your essay title"
date: 2026-06-15
category: Strategy
read_time: 7
excerpt: "One sentence that describes the argument."
---

Your essay content here, in Markdown.
```

Push to `main` — it deploys in ~60 seconds.

---

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000

---

## Structure

```
incertolab.github.io/
├── _config.yml          # Site settings
├── _layouts/
│   ├── default.html     # Base layout
│   └── post.html        # Essay layout
├── _includes/
│   ├── nav.html
│   └── footer.html
├── _posts/              # Essays go here
├── assets/
│   ├── css/main.scss    # All styles
│   └── favicon.svg
├── index.html           # Landing page
├── essays.html          # Archive
└── about.html           # About page
```
# incertolab.github.io

# Academic website

Jekyll site for GitHub Pages: home, research, writing, CV, and a math blog
(MathJax, theorem environments, RSS, light/dark mode). Type: Newsreader + IBM Plex Mono.

## Publish on GitHub Pages

1. Create a **public** repo named exactly `mauryan.github.io`.
2. Edit `_config.yml`: set `author.email` (URL and username are already set).
3. Push this folder (it includes `.github/workflows/pages.yml`):
   ```bash
   git init && git add . && git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/mauryan/mauryan.github.io.git
   git push -u origin main
   ```
4. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
5. Watch the **Actions** tab: both `build` and `deploy` must go green. The site
   is then live at https://mauryan.github.io/.

## Preview locally

```bash
bundle install
bundle exec jekyll serve      # http://localhost:4000
```

## Writing a post

Create `_posts/YYYY-MM-DD-title.md` with front matter:

```yaml
---
title: "My post"
tags: [topology]
summary: One line shown on the blog index.
---
```

Math: `$$...$$` inline (inside a sentence) or display (own paragraph).
Environments: `<div class="theorem" markdown="1"> ... </div>`; also `lemma`,
`proposition`, `corollary`, `definition`, `remark`, `example`, `proof`.
Macros such as `\Z`, `\Hom`, `\Spec` are defined in `_includes/head.html`.
Posts dated in the future are not published until that date.

## Banner artwork

The home-page banner is `assets/img/banner.svg` (a generated placeholder of nested
trefoil curves). Replace it with your own art: drop a file in `assets/img/` and change
`banner:` in the front matter of `index.md`, e.g. `banner: /assets/img/my-art.jpg`.
The art sits on the right; a dark gradient on the left keeps the name legible.
Colours, fonts and spacing are all CSS variables at the top of `assets/css/style.css`.

## Where things go

- Photo: `assets/img/profile.jpg` (then uncomment the `<img>` in `index.md`)
- CV / thesis PDFs: `assets/files/`
- Nav links: `nav:` in `_config.yml`

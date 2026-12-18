# Agent guide for felixsaretzky.github.io

Felix Saretzky's personal academic website. Jekyll site, originally based on the al-folio theme and trimmed down to what the site uses. Live at https://felixsaretzky.com/ (formerly https://felixsaretzky.github.io/, which redirects).

## Structure

- `_pages/`: About (home page), projects & more, Teaching, News, 404. `cv.md` and `publications.md` exist only locally (gitignored) until their content is ready.
- `_projects/`: one file per project card and page. Front matter: `title`, `description`, `period` (shown under the title), `importance`, `category`, `img` (card image), optional `video` (looping MP4, `img` is then its poster frame), `img_fit: contain` for diagrams, `redirect` plus `sitemap: false` for cards that point to a post or page.
- `_posts/`: blog posts with `layout: post`. `og_image` sets the link preview image.
- `_news/`: short inline news items on the home page.
- `_layouts/`: `default`, `page`, `post`, `about`, plus `cv` and `bib`, kept for the CV and publications pages.
- `_sass/_typography.scss`: article style after mgeipel.github.io (system font headings, Georgia text, 640 px column, date under the title).
- `assets/img/projects/` for images and poster frames, `assets/video/projects/` for animations. Use MP4 videos (`autoplay loop muted playsinline`) instead of GIFs.
- Work in progress kept local (gitignored): the agentic maintenance post and its project card.

## Build locally

Ruby 3.3 and ImageMagick come from Homebrew, the gems live in `vendor/`.

```bash
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"
bundle install
bundle exec jekyll serve        # http://localhost:4000, includes the local-only pages
JEKYLL_ENV=production bundle exec jekyll build
```

## Before every commit

1. `npx prettier --write` on the changed files.
2. Build locally and check the affected pages in light and dark mode and at phone width (390 px).
3. Commit messages follow `.github/GIT_WORKFLOW.md` (`feat:`, `fix:`, `style:`, `docs:`, `chore:`, `config:`, `perf:`).

## Rules

- Commit and push only when Felix asks. Everything in git appears under his identity only, never with AI attribution (see `CLAUDE.local.md`).
- Text written for the site uses no em dashes and no semicolons.
- Keep `google_site_verification` in `_config.yml`: it keeps the Google Search Console verification.
- Do not hide text for search engines. Research topics for Google live in `knows_about` and `description` in `_config.yml` (structured data and meta tags).

## Deploy

Custom domain `felixsaretzky.com` (registrar and DNS at Cloudflare, records set to DNS only, domain verified in GitHub Pages settings). The `CNAME` file in the repo root must stay, the build copies it to `gh-pages`.

`.github/workflows/deploy.yml` runs on every push to `main`: Jekyll build, PurgeCSS, fresh `?v=` hashes for the purged CSS files, then deploy to the `gh-pages` branch. GitHub Pages lets browsers cache pages for up to 10 minutes.

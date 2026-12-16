# Prajjwal Bhattarai's research website

A minimal Quarto profile, blog, and Artifacts page for <https://taoprajjwal.github.io>, replacing the Notion redirect. Uses only built-in Quarto layouts, listings, and the Cosmo theme. Styling variables live in `custom.scss`.

## Preview

Install [Quarto 1.11.9 or later](https://quarto.org/docs/download/), then run:

```sh
quarto render
quarto preview
```

The preparation environment has Quarto at `/Users/pb2276/.local/opt/quarto-1.11.9/bin/quarto` if it is not on your PATH.

`index.qmd` contains the minimal home page, `profile.jpg` is the portrait, `blog.qmd` lists posts, and `artifacts.qmd` links the local reports and poster. The four former Notion pages are now blog posts, each with the original introduction and its original PDF report next to the source file. Dates explicitly mark the migration rather than claiming original publication dates. The portrait, introductions and reports come from the existing public Notion site, with permission. The home page intentionally omits the longer bio and research background.

## Publish

GitHub Pages serves the generated site from `gh-pages`. A push to `main` triggers **Quarto Publish**, which renders the source and updates that branch. Generated files stay out of the source branch. Quarto 1.11.9 detects this destination from the Git remote and existing `gh-pages` branch; no `_publish.yml` is needed. Adding the same destination there would create duplicate publish targets.

The first publish replaced the Notion redirect on 16 December 2026 using the existing authenticated SSH remote. The old redirect and previous generated site remain in Git history (`f23ddc0` on `gh-pages`).

For a manual publish, run:

```sh
quarto publish gh-pages --no-browser
```

The [Actions page](https://github.com/taoprajjwal/taoprajjwal.github.io/actions) shows builds. Repository [Pages settings](https://github.com/taoprajjwal/taoprajjwal.github.io/settings/pages) should use **Deploy from a branch**, **gh-pages**, **/ (root)**. The publish job declares its required `contents: write` permission.

See [Quarto's GitHub Pages guide](https://quarto.org/docs/publishing/github-pages.html) for more.

## Write a post

Create `posts/YYYY-MM-DD-title/index.qmd` with YAML `title`, `date`, and `categories`. Keep its figures in the same folder and reference them by filename. The draft sample in `posts/2026-12-16-hello/` demonstrates equations, cross-references, captions and two-panel figures; delete it after writing the first real post.

Run `quarto preview`, then commit and push source changes to `main`. `draft: true` excludes a post from published listings and search. The RSS feed is `blog.xml`.

Shared post metadata sets `execute.freeze: true`. Prefer plain Markdown and figures exported from a separate research repository. If you later add executable cells, render the specific post locally and commit `_freeze/` so GitHub can reuse its outputs. Keep `/_site/` and `/.quarto/` ignored.

## Optional custom domain

Add a root `CNAME` file before publishing and configure DNS according to Quarto's guide. No custom domain is configured here.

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

## First publish: replace the redirect

The existing `gh-pages` branch contains the Notion redirect; the first Quarto publish will replace its generated contents. Its prior history remains in Git.

1. Ensure Git has push access to `taoprajjwal/taoprajjwal.github.io`. This checkout uses the existing authenticated SSH remote.
2. Commit the source changes, then run the first publish from this directory:

   ```sh
   quarto publish gh-pages --no-browser
   ```

3. Commit `_publish.yml`, which Quarto generates after a successful first publish. The publish Action needs this file.
4. In [Settings → Pages](https://github.com/taoprajjwal/taoprajjwal.github.io/settings/pages), select **Deploy from a branch**, **gh-pages**, **/ (root)**. The old site already uses `gh-pages`; verify this setting.
5. Ensure Actions are enabled. The workflow grants its job `contents: write`. If repository or organisation policy restricts this, allow the workflow's required write permission in [Settings → Actions → General](https://github.com/taoprajjwal/taoprajjwal.github.io/settings/actions).
6. Push the source branch and merge it into `main`. A push to `main` triggers **Quarto Publish**. Verify the run succeeds and the live home page stays at `https://taoprajjwal.github.io` instead of redirecting to Notion.

These steps follow [Quarto's GitHub Pages guide](https://quarto.org/docs/publishing/github-pages.html).

## Write a post

Create `posts/YYYY-MM-DD-title/index.qmd` with YAML `title`, `date`, and `categories`. Keep its figures in the same folder and reference them by filename. The draft sample in `posts/2026-12-16-hello/` demonstrates equations, cross-references, captions and two-panel figures; delete it after writing the first real post.

Run `quarto preview`, then commit and push source changes to `main`. `draft: true` excludes a post from published listings and search. The RSS feed is `blog.xml`.

Shared post metadata sets `execute.freeze: true`. Prefer plain Markdown and figures exported from a separate research repository. If you later add executable cells, render the specific post locally and commit `_freeze/` so GitHub can reuse its outputs. Keep `/_site/` and `/.quarto/` ignored.

## Optional custom domain

Add a root `CNAME` file before publishing and configure DNS according to Quarto's guide. No custom domain is configured here.

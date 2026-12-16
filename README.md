# Prajjwal Bhattarai's website

A Quarto website at <https://taoprajjwal.github.io>. Uses only Quarto's built-in Solana about layout, listings and Cosmo theme. All styling lives in the SCSS variables in `custom.scss`.

## Structure

- `index.qmd`: introduction, publications, social links and three latest blog articles.
- `blog.qmd`: the ten eligible articles imported from the separate Notion blog, sorted by their original dates. Each article has its own `posts/<slug>/index.qmd`, with local images beside it. The Photos entry and the two 2026 research entries are excluded.
- `research.qmd`: **Research, etc.**, with separate built-in listings for papers and miscellaneous reports.
- `research/papers/<slug>/index.qmd`: one page per paper, with bibliographic information from Google Scholar and paper/PDF/resource links. Add project descriptions, figures and further resources directly to these pages. Polyphony's supplement is linked under the paper.
- `research/notes/<slug>/index.qmd`: the four original class reports, with their PDFs and poster. These are research material, separate from the personal blog.
- `_templates/post/`: an unpublished starter illustrating equations, captions and side-by-side figures. Copy this folder into `posts/`, edit the metadata, and remove `draft: true` when ready.
- `content-migration.json`: source inventory, original dates and exclusions for auditing the import.

The design takes inspiration from <https://jmgirard.com/> and uses the requested palette: `#000505`, `#3b3355`, `#5d5d81`, `#bfcde0`, `#fefcfd`. The original brief's variable-only styling and built-in layout constraints are retained.

## Preview

Install [Quarto 1.11.9 or later](https://quarto.org/docs/download/), then run:

```sh
quarto render
quarto preview
```

The preparation environment has Quarto at `/Users/pb2276/.local/opt/quarto-1.11.9/bin/quarto` if it is not on your PATH.

## Writing and research updates

For a post, create `posts/YYYY-MM-DD-title/index.qmd` with `title`, `date`, and `categories`. Put exported PNG/SVG figures beside the post. Plain fenced code examples do not execute. The blog feed is `blog.xml`; it contains personal blog articles only.

For a paper, copy an existing `research/papers/<slug>/` folder. Update `title`, `paper-authors`, `date`, `description`, `venue`, and links. `description` is the short citation displayed in the paper list; full bibliographic details belong on the individual page. The existing paper pages have an HTML comment marking where to add future overview, results and resources; there are no public placeholder sections.

Both content areas set `execute.freeze: true`. Keep research code in its own repository. If executable cells are introduced later, render the individual page locally and commit `_freeze/` so GitHub can reuse its outputs.

Quarto aliases preserve `/artifacts.html`, the previous four `/posts/<report>/` URLs, and older report paths after the research reorganisation.

## Publish

Push source changes to `main`. **Quarto Publish** renders the site and updates the `gh-pages` branch; GitHub Pages serves that generated branch. `/_site/` and `/.quarto/` remain ignored.

Quarto 1.11.9 detects the destination from the Git remote and existing `gh-pages` branch. No `_publish.yml` is required; duplicating that detected target in a publish file creates ambiguous destinations.

For a manual publish:

```sh
quarto publish gh-pages --no-browser
```

See [Actions](https://github.com/taoprajjwal/taoprajjwal.github.io/actions) for builds and [Quarto's publishing guide](https://quarto.org/docs/publishing/github-pages.html) for hosting details.

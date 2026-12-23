# NanoGPT Pro — `website` branch

This orphan branch hosts **only** the project homepage for GitHub Pages:

- `index.html` — the NanoGPT Pro landing page
- `.nojekyll` — serve assets verbatim

Primary deployment:

- `https://nanogptpro.github.io/nanogptpro/`

`yfz.ai` does not carry a copy: `yfz.ai/projects/nanogptpro/` and
`yfz.ai/blog/nanogptpro/` redirect to the address above.

## Why this branch exists

The `main` branch of this repo ships the full release tree (`nanogptpro/config/`,
`data_recipes/`, and the ~16k-file `lm-evaluation-harness/`). The homepage does
not need that payload. Keeping the GitHub Pages branch as a tiny orphan branch
makes the public website fast to fetch and deploy.

## Maintenance

1. Edit `index.html` here on `website`. Keep it lightweight — homepage assets
   only. **Never merge `main` into this branch.**
2. Deploy or refresh `https://nanogptpro.github.io/nanogptpro/` from this
   branch.

GitHub Pages rebuilds on every push to this branch, and the `yfz.ai` redirects
need no update.

# Documentation preview

Every push to `preview` builds and publishes the branch at:

https://opsshieldllp.github.io/documentation/

The workflow checks out the exact documentation revision that triggered it and a
pinned commit from the private `opsshieldllp/docusaurus` template. It installs the
template's locked dependencies and uploads only the compiled site to GitHub Pages.
The template source remains private.

## Repository settings

- GitHub Actions must be enabled.
- Settings → Pages → Build and deployment → Source must be **GitHub Actions**.
- The `github-pages` environment permits deployments only from `preview`.
- `DOCUSAURUS_PREVIEW_DEPLOY_KEY` is a repository Actions secret containing a
  dedicated read-only SSH deploy key for `opsshieldllp/docusaurus`. It cannot push
  changes to the template. Never commit the key or print it in workflow logs.

## Updating the preview

Push documentation commits to `preview`, then check the **Documentation preview**
workflow under Actions. A failed build leaves the previous successful preview live.
Changes to `main` do not publish this preview or deploy the production server.

To update the template, change the pinned `ref` in
`.github/workflows/preview-pages.yml` to a reviewed template commit that supports
`DOCS_URL`, `DOCS_BASE_URL`, and `DOCS_PREVIEW`. Template changes alone do not trigger
a documentation deployment.

Preview builds have a banner, trailing-slash routes, and search-engine noindex
metadata. Production Algolia search still uses the production index, so unpublished
content should be reviewed through the preview navigation and direct links.

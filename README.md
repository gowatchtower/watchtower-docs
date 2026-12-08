# Watchtower Documentation

This is the source repository for [Watchtower's](https://github.com/nicholas-fedor/watchtower) documentation site.

The site is published via Cloudflare Pages and is available at [https://gowatchtower.org/](https://gowatchtower.org/).
It is built with [Hugo](https://gohugo.io/) and the [Hextra](https://github.com/imfing/hextra) theme.

## Prerequisites

- [Hugo Extended](https://gohugo.io/installation/)
- [Go](https://go.dev/) (for Hugo Modules)

## Local development

```bash
hugo mod get
./scripts/build-tplprev.sh
hugo server
```

`build-tplprev.sh` builds the template preview's WebAssembly files into `static/`, which are not committed.
`task serve` runs all three steps.

Open <http://localhost:1313/>

To preview the published site with this checkout as `nightly`:

```bash
task preview:build
task preview:serve
```

Open <http://localhost:1314/>

## Build

```bash
hugo mod get
./scripts/build-tplprev.sh
hugo --gc --minify
```

Output is written to `public/`.

## Versioned docs

Versions follow mike's layout, so the legacy MkDocs builds and the Hugo builds share one site.
Each version has its own directory (`nightly/`, `v1.24.0/`, `latest/`), and both version selectors read the root `versions.json`.

The `cf-pages` branch holds the published site.
The Build and Publish Site workflow (`.github/workflows/hugo.yaml`) updates it.
A push to `main` rebuilds `nightly`.

Each tag, such as `v1.24.0`, marks the commit that documents that Watchtower release.
Pushing a tag builds it as its own version, and as `latest` when it is the newest release.

The workflow uses two composite actions in `.github/actions/`.
`build-versioned-docs` builds one version into a worktree of the site branch, and `publish-versioned-docs` commits and pushes it.

The site's root holds only the files in `site-root/`.
Its `index.html` redirects to `latest/`.
Its `404.html` answers every missing path, including those inside a version, and sends the unversioned URLs of the older docs to the same page in `latest/`.
Each publish replaces the root with these files and removes the versions' own 404 pages.

## Cloudflare Pages

| Setting                | Value      |
|------------------------|------------|
| Production branch      | `cf-pages` |
| Build command          | (none)     |
| Build output directory | `/`        |

Custom domain: `gowatchtower.org` (configure in Cloudflare Pages → Custom domains).

The zone's Response Header Transform Rules set the security headers, including the Content-Security-Policy.
Its `script-src` must allow inline scripts, which the pages use, and `'wasm-unsafe-eval'`, which the template preview needs.

## Content layout

Documentation lives under `content/` with URL paths matching the legacy MkDocs site (no `/docs/` prefix), within each version's directory:

- `/quickstart/`
- `/getting-started/`
- `/configuration/`
- `/notifications/`
- `/http-api/` (nav label: API)
- `/advanced-features/`

Static assets are in `static/`, such as the logo, the favicon, and the template preview's form.

## Template preview

The notification template preview is a nested Go module at `tools/tplprev/` (`github.com/gowatchtower/tplprev`).
The `template-preview` shortcode inlines `static/template-preview/form.html`.

Its WebAssembly build is not committed. The site workflow compiles it with the `build-tplprev` action before each site build.
Build it locally, and again after changing the module, with:

```bash
./scripts/build-tplprev.sh
```

Run module tests with `go -C tools/tplprev test ./...`.

CI runs tplprev tests, golangci-lint, gosec, and govulncheck, and builds the template preview and the site. The same workflow publishes the site to `cf-pages`.

## Theme

Managed via Hugo Modules (`github.com/imfing/hextra`). Do not add files under `themes/`.

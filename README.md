# Hugo Personal Site

A personal portfolio-style website built with Hugo and the Ananke theme.

## About

This repository contains a statically generated site with an about page and a blog-style post section. It is configured to build and deploy to GitHub Pages through GitHub Actions.

## Requirements

- Hugo Extended 0.138.0 or compatible
- Git

## Run locally

```sh
git clone https://github.com/alpiedra/practicaTaller.git
cd practicaTaller
hugo server
```

Open the local address printed by Hugo, typically `http://localhost:1313/`.

## Build

```sh
hugo --minify
```

Generated files are written to `public/`.

## Deployment

The workflow in `.github/workflows/hugo.yml` installs Hugo, builds the site, uploads the generated files, and deploys them to GitHub Pages when changes are pushed to `master`.

## Structure

- `content/` - pages and posts.
- `hugo.toml` - site configuration.
- `public/` - generated static output.
- `.github/workflows/hugo.yml` - GitHub Pages deployment workflow.

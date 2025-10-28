![FND Github-Docs](https://user-images.githubusercontent.com/14855515/161173790-970fe580-fe58-4a6d-8934-2d501e2b1299.png)

# FND Website (Docusaurus 2)

This repository contains the source for the FND documentation website built with Docusaurus 2.

## Prerequisites

- Node.js 18+ (recommended)
- Yarn (v1) or npm
- Git

Development container: Ubuntu 24.04.2 LTS.

## Installation

Install dependencies:

```bash
yarn install
# or
npm install
```

## Local development

Start the dev server:

```bash
yarn start
# or
npm run start
```

The dev server runs at http://localhost:3000 by default. If you need to open the site in the host's default browser from the devcontainer, run:

```bash
"$BROWSER" http://localhost:3000
```

Most changes are hot-reloaded; no restart required for content edits.

## Build

Create a production build:

```bash
yarn build
# or
npm run build
```

Static output is generated into the `build` directory.

## Deployment

Example for GitHub Pages:

```bash
GIT_USER=<Your GitHub username> USE_SSH=true yarn deploy
```

Adjust deployment method to your hosting provider as needed.

## Troubleshooting

- If packages fail to install, remove `node_modules` and reinstall.
- Ensure Node.js version matches project expectations: `node -v`.
- Check Docusaurus docs: https://v2.docusaurus.io/docs/

## Contributing

- Update docs under `docs/` and sidebar in `sidebars.js`.
- Run `yarn start` to preview changes locally.
- Open a PR with a clear description of changes and testing steps.

# Project Documentation

This site bundles auto-generated API docs for multiple languages. On each push to **main**, GitHub Actions rebuilds these sections (only ones that match files in your repo will appear):

- **JavaScript / TypeScript** → [API (JS/TS)](api/ts/index.html) *(TypeScript via TypeDoc; JavaScript via JSDoc)*
- **Python** → [API (Python)](api/python/index.html) *(pdoc)*
- **C / C++ / Java** → [API (Doxygen)](api/doxygen/index.html) *(Doxygen HTML)*

> If a link 404s, it just means your repo doesn't have that language yet or the generator was skipped.

## Local preview

```bash
# 1) (optional) create a venv for python
python -m venv .venv && source .venv/bin/activate

# 2) install site deps
pip install mkdocs mkdocs-material pdoc

# 3) (optional) JS/TS doc tools
npm i -g typedoc jsdoc

# 4) (optional) doxygen for C/C++/Java
# macOS: brew install doxygen graphviz
# ubuntu: sudo apt-get update && sudo apt-get install -y doxygen graphviz

# 5) generate API docs into docs/api/*
bash .github/scripts/build_api_docs.sh

# 6) serve the site locally
mkdocs serve
```

## How it works

- A single **MkDocs** site lives in `/docs`.
- Language-specific generators write HTML into subfolders of `docs/api/`:
  - `docs/api/ts/` for JS/TS (TypeDoc or JSDoc)
  - `docs/api/python/` for Python (pdoc)
  - `docs/api/doxygen/` for C/C++/Java (Doxygen)
- The GitHub Action in `.github/workflows/docs.yml` runs this on every push to `main` and publishes to GitHub Pages.

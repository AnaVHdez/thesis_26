# thesis

![PyPI version](https://img.shields.io/pypi/v/pre_processing.svg)

Document assessment for clinical trials forms.

* Created by **[Ana Valentina Hernandez](https://github.com/AnaVHdez)**
  * PyPI: https://pypi.org/user/AnaVHdez/
* PyPI package: https://pypi.org/project/pre_processing/
* Free software: MIT License

## Features

* TODO

## Documentation

Documentation is built with [Zensical](https://zensical.org/) and deployed to GitHub Pages.

* **Live site:** https://AnaVHdez.github.io/final_master_project/
* **Preview locally:** `just docs-serve` (serves at http://localhost:8000)
* **Build:** `just docs-build`

API documentation is auto-generated from docstrings using [mkdocstrings](https://mkdocstrings.github.io/).

Docs deploy automatically on push to `main` via GitHub Actions. To enable this, go to your repo's Settings > Pages and set the source to **GitHub Actions**.

## Development

To set up for local development:

```bash
# Clone your fork
git clone git@github.com:your_username/pre_processing.git
cd pre_processing

# Install in editable mode with live updates
uv tool install --editable .
```

This installs the CLI globally but with live updates - any changes you make to the source code are immediately available when you run `final_master_project`.

Run tests:

```bash
uv run pytest
```

Run quality checks (format, lint, type check, test):

```bash
just qa
```

## Author

thesis was created in 2026 by Ana Valentina Hernandez.

Built with [Cookiecutter](https://github.com/cookiecutter/cookiecutter) and the [audreyfeldroy/cookiecutter-pypackage](https://github.com/audreyfeldroy/cookiecutter-pypackage) project template.

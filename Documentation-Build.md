---
type: reference
up: "[[Home_yarp]]"
tags: [documentation, sphinx, build-process]
related: "[[Package-Architecture]]"
---

# Documentation Build

How YARP's code documentation in `docs/` is generated. The docs are a Sphinx site driven primarily by **sphinx-autoapi**, which parses the `yarp/` source statically (it does not import the package), so a doc build does **not** require YARP's heavy runtime dependencies (RDKit, xTB, etc.) to be importable.

## Toolchain

| Tool | Role |
|---|---|
| `sphinx-build` / `make html` | Core builder. |
| `sphinx-autoapi` (`autoapi.extension`) | Static API extraction — the primary doc generator (`autoapi_dirs` → `../../yarp`). |
| `sphinx-rtd-theme` | HTML theme. |
| `pandoc` | Converts `README.md` and `LICENSE.md` to `.rst`. |
| Napoleon, mathjax, viewcode, autosummary | Sphinx extensions (see `docs/source/conf.py`). |

## Canonical build

The intended path (`docs/README.md`): activate the `yarp` conda env, then from `docs/`:

```bash
./update_docs.sh   # cleans old rst, converts README/LICENSE, runs sphinx-apidoc, make html, opens browser
./open_docs.sh     # or: open build/html/index.html
```

Output lands in `docs/build/html/index.html`.

## Building without the conda env

`update_docs.sh` assumes the `yarp` conda env provides the Sphinx tooling. If no such env exists, a minimal virtualenv is sufficient because AutoAPI does not import the package:

```bash
python3.10 -m venv docsenv && source docsenv/bin/activate
pip install sphinx sphinx-autoapi sphinx-rtd-theme myst-parser   # pandoc from brew
```

Then run the same steps as `update_docs.sh` (clean rst → pandoc README/LICENSE → `sphinx-apidoc` → `make html`).

**Verified 2026-07-15**: build succeeded with 276 warnings, 95 HTML pages. Most warnings are docstring-format nits in the source. Two are structural and pre-existing in the hand-written `docs/source/index.rst`:

- `unknown document: 'usage'` — `:doc:\`usage\`` targets a `usage.rst` that does not exist.
- `undefined label: 'readme'` — `:ref:\`install <README>\`` targets an undefined label.

These plus the stale flat-module toctree in `index.rst` are tracked in [Package Architecture](Package-Architecture#observations-worth-knowing). They do not block the build (warnings, not errors).

## Improvement candidates (not yet done)

- Add the Sphinx deps to `environment.yml` so the documented `./update_docs.sh` path works out of the box.
- Fix `index.rst` dangling references and the stale module toctree.
- Reconcile the `conf.py` `release = '0.4.0'` with `setup.py` `3.0.0`.

See also: [Package Architecture](Package-Architecture), [YARP Overview](YARP-Overview)

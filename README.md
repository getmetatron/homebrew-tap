# Homebrew Tap for Metatron

Formulae for [**Metatron**](https://getmetatron.com) — capture your codebase's
implementation decisions as structured records and serve them to AI coding agents
over MCP.

> **Recommended: install with `uv` or `pipx`, not Homebrew.**
> Metatron depends on tree-sitter grammars and Rust extensions. PyPI ships prebuilt
> wheels for all of them, so `uv`/`pipx` install in seconds with no compiler. The
> Homebrew formula here builds everything **from source** and is **experimental** —
> the tree-sitter C grammars don't compile reliably across machines.

## Install (recommended)

```sh
uv tool install getmetatron      # https://docs.astral.sh/uv/
# or
pipx install getmetatron         # https://pipx.pypa.io
```

Both put the `metatron` command on your PATH in an isolated environment — and avoid
the `externally-managed-environment` (PEP 668) error you'd get from a global
`pip install` on Homebrew/macOS or Debian/Ubuntu Python.

Upgrade later:

```sh
uv tool upgrade getmetatron       # or: pipx upgrade getmetatron
```

## Homebrew (experimental — may fail to build)

```sh
brew install getmetatron/tap/metatron
```

This compiles every dependency from source. The tree-sitter grammars in particular
may fail to build depending on your toolchain. **If it errors, use `uv`/`pipx`
above** — that's the supported path. (Precompiled bottles may be added later.)

## Links

- Project & source: https://github.com/kerbelp/metatron
- Website: https://getmetatron.com
- PyPI: https://pypi.org/project/getmetatron/

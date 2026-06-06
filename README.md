# Homebrew Tap for Metatron

Homebrew formulae for [**Metatron**](https://getmetatron.com) — capture your
codebase's implementation decisions as structured records and serve them to AI
coding agents over MCP.

## Install

```sh
brew install getmetatron/tap/metatron
```

…or tap once, then install by name:

```sh
brew tap getmetatron/tap
brew install metatron
```

Upgrade later:

```sh
brew update && brew upgrade metatron
```

## Why brew (and the alternatives)

`metatron` is a Python CLI. `brew install` gives you the `metatron` command on
your PATH in an isolated environment — no PEP 668 "externally-managed" errors.
If you'd rather not use Homebrew, [`uv`](https://docs.astral.sh/uv/) and
[`pipx`](https://pipx.pypa.io) work too:

```sh
uv tool install getmetatron     # or: pipx install getmetatron
```

## Links

- Project & source: https://github.com/kerbelp/metatron
- Website: https://getmetatron.com
- PyPI: https://pypi.org/project/getmetatron/

## Maintainers

Bumping the formula to a new release:

```sh
# update url + sha256 to the new sdist, then refresh the pinned dependencies:
brew update-python-resources getmetatron/tap/metatron
brew audit --strict getmetatron/tap/metatron
```

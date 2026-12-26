# obsidian-releases

Level: Installed by others

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `practice/writing.md`.

## Commands

```bash
python3 -m json.tool community-plugins.json > /dev/null && python3 -m json.tool community-css-themes.json > /dev/null
```

## Map

`community-plugins.json` and `community-css-themes.json` are the public registries.

## Traps

Preserve identifiers and avoid repository-wide reformatting for a single listing.

## Differences

The forge names `master` as the default branch. Use it as the base for new work unless the project specifies a different target.

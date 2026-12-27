# AGENTS.md — how to work in this repository

A first Git and GitHub practice repository with an empty Python starter and an image.

## Quick start

```bash
git clone https://github.com/NotAFatalist/repo2.git
cd repo2
```

There is no runnable entry point; this is a documentation and Git-practice repository.

## Checks

manual review of the changed Markdown

The command must exit `0`. A check that examined nothing is not a pass.

## Rules

1. Keep changes small; one commit, one reason.
2. Do not invent facts, versions or numbers: take them from a command or a file.
3. No secrets, machine paths or personal data: use placeholders.
4. Text files are UTF-8 without BOM and use LF line endings.
5. Update [README.md](README.md) and [CHANGELOG.md](CHANGELOG.md) when behaviour or usage changes.

## Do not

- Commit API keys, tokens or local absolute paths.
- Rewrite unrelated code or delete existing material without a reason.
- Rename the default branch.

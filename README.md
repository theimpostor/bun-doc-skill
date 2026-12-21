# Bun Documentation Skill

[Bun](https://bun.com) [documentation](https://bun.com/docs) packaged as an [agent skill](https://agentskills.io). The skill removes site markup and organizes over 1,300 pages by topic, including the compiler, formatter, and linter rule catalog.

The bundled snapshot uses the official [`bun-v1.5.0` release tag](https://github.com/oven-sh/bun/tree/bun-v1.5.0/docs). Run this command to regenerate it.

```sh
python3 skills/bun-docs/scripts/refresh_references.py --ref bun-v1.5.0
```

Omit `--ref` to refresh from the combined docs feed, which can lag new releases. Snapshot provenance is recorded in `skills/bun-docs/references/index.md` and `metadata.json`.

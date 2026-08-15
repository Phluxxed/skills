Skills are organized into bucket folders under `skills/`:

- `engineering/` — daily code work
- `productivity/` — daily non-code workflow tools
- `misc/` — retained upstream material, not promoted
- `in-progress/` — beta material, not promoted
- `deprecated/` — retired material

Every promoted skill appears in the top-level `README.md`. Non-promoted skills do not.

Each skill entry in a README links its name to its `SKILL.md`. Engineering and productivity skills also have a human-facing page under `docs/<bucket>/<skill-name>.md`; follow [.agents/writing-docs.md](./.agents/writing-docs.md) whenever promoted behavior changes.

Every promoted skill carries `agents/openai.yaml`. User-invoked skills set `policy.allow_implicit_invocation: false`; model-invoked skills omit that policy. See [.agents/invocation.md](./.agents/invocation.md).

[`ask-matt`](./skills/engineering/ask-matt/SKILL.md) maps every user-reachable skill. Update it whenever a user-reachable skill is added, renamed, removed, or changes its place in the flows.

Install wording is canonical in [.agents/install-block.md](./.agents/install-block.md). The `.claude-plugin/` directory and Claude-oriented ADRs are preserved upstream compatibility assets, not active Codex installation surfaces.

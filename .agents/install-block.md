# The canonical install block

This fork targets Codex. `README.md`, `.changeset/*`, and every page under `docs/` must use this installation route.

## Codex — skills.sh

<canonical-block name="skills-sh-whole-set">

```bash
npx skills@latest add Phluxxed/skills --agent codex --global
```

Select the promoted engineering and productivity skills, including `setup-matt-pocock-skills`.

</canonical-block>

…and the single-skill form wherever one skill is named on its own. Note that **`docs/` pages are not a consumer of this block**: ai-hero renders the install widget above the body, so a page that writes the commands out duplicates it. See [writing-docs.md](./writing-docs.md).

<canonical-block name="skills-sh-one-skill">

```bash
npx skills@latest add Phluxxed/skills --agent codex --global --skill=<name>
```

```bash
npx skills@latest update <name>
```

</canonical-block>

`skills@latest` is the pinned spelling. Pages under `docs/` carry no command because their site template renders the install widget.

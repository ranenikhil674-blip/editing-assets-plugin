# editing-assets plugin

One skill, `editing-assets`, that turns three Google Drive editing bundles into a searchable asset map for Claude.

- `skills/editing-assets/SKILL.md`: the workflow and quick picker
- `references/catalog.md`: every folder with its Drive ID
- `references/recipes.md`: style recipes (vintage, VHS, hype reel, wedding, horror and more)
- `references/apply.md`: blend modes, LUT install paths, and .drfx/.prfpset/.mogrt install steps

Needs the Google Drive connector to list deeper folders.

## Install in Claude Code
```
/plugin marketplace add "<path to this folder's parent>/editing-assets-plugin"
/plugin install editing-assets@editing-assets-local
```

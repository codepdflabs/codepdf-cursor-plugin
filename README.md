# CodePDF Plugin for Cursor IDE

Bundles `.cursor-plugin/plugin.json`, remote Streamable HTTP `mcp.json` (`https://codepdf.dev/api/mcp`), the `rules/codepdf.mdc` rule, and the `codepdf` skill.

## Structure

```text
plugins/cursor/
├── .cursor-plugin/
│   └── plugin.json        # Cursor plugin manifest
├── mcp.json               # Streamable HTTP MCP server
├── rules/
│   └── codepdf.mdc       # Cursor rule
└── skills/
    └── codepdf/
        └── SKILL.md       # Bundled skill
```

## Install Manually (Project or Global)

- Copy `mcp.json` into `.cursor/mcp.json` (or `~/.cursor/mcp.json`).
- Copy `rules/codepdf.mdc` into `.cursor/rules/codepdf.mdc`.
- Copy `skills/codepdf/` into `.cursor/skills/codepdf/` (or `.agents/skills/codepdf/`).

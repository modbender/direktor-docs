# Direktor Docs

Public documentation for **Direktor** — the Unreal Engine editor plugin that exposes the editor to AI assistants over the Model Context Protocol.

- Product: [Direktor on Fab](https://www.fab.com/listings/705e4c0e-ba8f-460d-aad1-28e2efba04ed)
- MCP bridge: [`unreal-direktor-mcp`](https://www.npmjs.com/package/unreal-direktor-mcp)

## What's in here

The Markdown under `docs/` is the source of truth for Direktor's documentation site. It is written in [Starlight](https://starlight.astro.build/)-flavored Markdown and synced into the [modbender-docs](https://github.com/modbender) site at build time, where it's published.

```
docs/
├── index.mdx            Landing page
├── what-is.md           Overview
├── installation.mdx     Install from Fab + requirements
├── quick-setup.mdx      Connect an AI client
├── tools.md             The 52 editor tools plus the bridge's editor_recover and project_build
├── capability-catalog.md  Reaching the rest of Unreal by reflection
├── security.md          Local security model
├── python.md            run_python and console tools
├── troubleshooting.md   Common issues
├── faq.md               Frequently asked questions
└── changelog.md         Release notes, starting with 0.3.0
```

## Editing

Each page is a standalone Markdown/MDX file with `title`, `description`, and an optional `sidebar.order` in its frontmatter. Add a page by dropping a new file in `docs/` and giving it the next sidebar order. No build step is required to edit — the docs site picks the folder up on its next build.

## License

Documentation content is provided for use with the Direktor plugin.

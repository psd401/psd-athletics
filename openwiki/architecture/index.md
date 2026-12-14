# Files

- [Current app structure](current-app.md)
- [Layers and boundaries](layers-and-boundaries.md) - How route handlers, server actions, the shared lib domain modules, the database layer (Postgres or in-process PGlite), photo storage adapters and scheduled jobs depend on each other, and why the Studio and the MCP server share one library for permissions and audit.
- [Planned architecture and build phases](planned-architecture.md) - The intended end state for PSD Athletics, organized by the SPEC §11 build phases, with the code evidence for each phase and an explicit list of planned pieces that are not yet built (Arbiter sync, Studio schedule sync, MCP dry-run, photo-release holds, launch migration).

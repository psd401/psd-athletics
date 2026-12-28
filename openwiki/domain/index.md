# Files

- [Data model and migrations](data-model.md) - The implemented Drizzle schema for PSD Athletics, grouped by domain (schools and teams, people and auth, roles, schedule, content, followers and alerts, agents and audit), with enum values, key constraints, the three committed migrations, the seed mapping, and the rules for changing the schema safely.
- [Photos](photos.md)
- [Roles, permissions, audit and undo](roles-permissions-privacy.md) - The role grant maps, the single can() permission module shared by the Studio and MCP, publish and takedown rules, the audit log with its 30-minute undo window, and the student privacy constraints, as implemented in lib/permissions, lib/audit and the Studio and MCP callers.
- [Schedules, game states and calendar output](schedule-and-game-states.md) - How the pure schedule logic in lib/schedule derives game states from source status and the Pacific clock, formats results, opponents and times, filters and groups games for the hub, school and team views, and emits ICS files and calendar subscription links.

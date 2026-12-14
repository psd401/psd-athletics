# Files

- [Planned data model](data-model.md) - The planned entity model from SPEC §5 for PSD Athletics (schools, teams, people and roles, games and schedule changes, stories, photos, roster, followers and alerts, agent connections, audit log, rules). Nothing is implemented; the repo has no ORM, schema or migrations yet.
- [Photos and albums](photos.md)
- [Roles, permissions and privacy rules](roles-permissions-privacy.md) - How the single permission module (can() over role grants, school and team scope, the assistant-publish rule) decides access for the Studio, the MCP server and photo routes, how agents inherit the connecting person's grants, and the student privacy rules for photos, roster data and MCP output.
- [Stories, team feed and roster content](stories-and-feed.md) - How coaches draft and publish stories (including agent-drafted recaps), post photo, score and note items to the team feed, publish roster entries and coach notes, and how the resulting content reaches school and team pages, with the permissions and undo rules that govern each step.

# Files

- [Application architecture and module map](current-app.md)
- [Request, data access and runtime paths](runtime-and-data-access.md) - How a request becomes data in the athletics app. Covers page and route-handler entry, appDb selection between Postgres and a per-process in-memory PGlite, fixture seeding, actor loading, the Pacific time clock, and the deliver-alerts job entrypoint.

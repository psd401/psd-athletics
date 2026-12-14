# Files

- [MCP server and AI assistant connections](mcp-server-and-agents.md) - How the /mcp endpoint serves seven PSD athletics tools to OAuth-connected AI assistants, acting with exactly the connecting person's grants, audited per connection, with revocation that refuses tokens issued before it.
- [Schedule sync and follower alerts](schedule-sync-and-alerts.md) - Arbiter schedule sync (read-only source of truth, specified change-detection and hold rules, not yet implemented) and the implemented follower alert path, covering sign-up with code verification, the alert outbox, quiet hours, one message per change, finals, email and text delivery, and STOP handling.

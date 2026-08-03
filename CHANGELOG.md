# Changelog

All notable changes to the Wapiworld Claude plugin are documented here. This
project follows Semantic Versioning. Every published content change requires a
version bump because Claude Code uses the explicit plugin version as its update
cache key.

## 0.1.1

- The `whatsapp-operations` skill is now published from the canonical
  [wapiworld/skills](https://github.com/wapiworld/skills) source, which also
  serves `npx skills add wapiworld/skills` — one source, no drift.
- Skill frontmatter gains `license`, `compatibility` and `metadata`
  (author, version, repository) keys.
- No tool coverage changes.

## 0.1.0

Initial prepared release.

- One `whatsapp-operations` skill covering all seven core connector tools and
  the project-overview MCP App.
- Wapiworld's production remote MCP configured for per-user OAuth.
- Bounded, tenant-scoped project, sender, recording-policy, and webhook-health
  guidance.
- Recorded message bodies, previews, contact identifiers, secrets, QR data,
  and raw provider errors explicitly outside the connector boundary.
- Exact sender/recipient/text confirmation, one call, no automatic retry, and
  delivery caveats for the destructive, open-world, non-idempotent send.

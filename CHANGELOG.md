# Changelog

## Unreleased

### Added
- JSON decision export (#2): `export --format json` emits every decision — superseded included, marked by status, with supersedes/superseded_by links and stable IDs — in the canonical shape, `made_at` as ISO 8601 with offset, so other tools can import the full chain. Markdown export remains the default, unchanged.
- Discovery + namespace filter (#10, #12): `memory_stats` now lists the agent IDs already in use; new read-only `list_subjects(prefix)` browses subjects under a namespace with fact counts; `recall` accepts an optional `subject_prefix` scoping facts, decisions and conflicts to one namespace (unfiltered recall unchanged). No database schema change.
- Optional compact recall (`recall(..., compact=True)` in Python or `compact: true` over MCP) omits indexed copies and raw sources of facts already in the response. Unrelated hits and conflict warnings remain visible, and the default full response is unchanged.
- Read-only `fact_provenance(fact_id=...)` returns one non-pending fact and its raw source when available. No database schema change.

## 0.3.4 — 2026-12-14

### Added
- Optional HTTP token protection: when `MIRSAD_TOKEN` is set, every route requires `Authorization: Bearer <token>`; without it, behaviour is unchanged (local-first default). The server warns when binding to a non-local address without a token.
- Owner-only purge: `python -m mirsad.cli --db ~/mirsad.db purge --term <term>` previews counts only; adding `--yes` deletes permanently, including history, episodes and the search index. Deliberately not an MCP tool — an agent can never erase the memory.

### Credit
- First external contribution, by **Moutia Bouguerra** (PR #9): token protection + owner-only purge, with 8 new tests including one proving no delete tool is exposed over MCP. Thank you.

### Known minor notes
- `?token=` is accepted on all routes, not only the map page.
- Core purge defaults `dry_run=False`; the safety preview is enforced at the CLI layer.

(0.3.3 was skipped to avoid confusion with an unconfirmed Glama report of that version on 2026-12-10; PyPI never carried 0.3.3.)

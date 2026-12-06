# Changelog -- common-thread-mcp

`@skyphusion/common-thread-mcp` publishes to npm on a `v*` tag push. Newest first.

## v0.2.1

- Update Vitest and its V8 coverage provider (#56).
- Update the Node.js type definitions to 26.6.11 (#57).

## v0.2.0 -- 2026-12-02

- **breaking:** `COMMON_THREAD_API_URL` is now required. The default `https://common-thread-backend.skyphusion.org` is removed because the hosted backend was retired 2026-11-09 and no longer resolves; the server exits at startup with an error naming the variable when it is unset. Docs say self-host only.
- **fix:** `verify_manifest` sets `isError` when the manifest has zero signatures, with "no signatures" in the error text, so an unsigned manifest no longer reads as success (#21).
- **fix:** `verify_manifest` sets `isError` when any signature fails verification (#18).
- **fix:** `get_packet` with `format=pdf` and no `run_id` now returns an error instead of reporting success on a non-PDF body (#16).
- **fix:** `attribute` sends a numeric `randomization_seed` as a string so the API honors it (#17).
- **fix(deps):** `cross-spawn` is bumped to 7.1.2 for GHSA-ghv9-86vm-4v8m (#54).
- **fix(ci):** the coverage job runs the real test suite (fc#2279, #46).
- **docs:** full operator/agent guide (`docs/mcp.md`), parity matrix, security notes; README as front door.

## v0.1.1 -- 2026-08-07

- Public registry metadata verify after publish; package readable on npmjs.

## v0.1.0 -- 2026-08-07

- Initial MIT stdio MCP: full website/API tool surface (investigations, seeds, ingest, attribution, packets, archive, debug).

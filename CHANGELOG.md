# Changelog

All notable changes to `faf-agent` will be documented in this file. This About Repo tracks the public-facing release history; internal commits live in the private source repo.

## [0.1.4] - 2026-05-11

### Fixed
- Memory calls to mcpaas.live work alongside Sessionless MCP

## [0.1.3] - 2026-05-11

### Fixed
- `citations.json` ships inside the package

## [0.1.2] - 2026-05-11

### Fixed
- The `faf-agent-mcp` command is installed with the package

## [0.1.1] - 2026-05-07

### Fixed
- `cite` finds close matches for a topic
- `validate_faf` and `score_faf` say they are not implemented yet and point to faf-cli
- Clearer refusals for questions outside scope

## [0.1.0] - 2026-05-04

### Added
- Initial release of FAF Agent — *The Voice of FAF*
- Format-grade MCP server: cites the FAF spec on every answer or refuses out-of-scope
- IANA-registered media type support: `application/vnd.faf+yaml`, `application/vnd.fafm+yaml`
- Dogfoods FAF format at TROPHY 100% (faf_version 2.5.2)
- Spec citations (15 spec-section pointers — extends to 30 in v0.2.0)
- Apophatic refusal templates for out-of-scope queries
- WJTTC test suite (Aero tier — sealed-artifact byte-equality; Tyres tier — live GitHub anchor verification)

### Format
- The agent is exactly the size of FAF. No more, no less.
- Bi-sync with FAF: same size, same growth, same substrate.
- See [`Soul.md`](Soul.md) for the voice contract (v0.2.0, LOCKED).

---

`.faf 🐘🎙️`

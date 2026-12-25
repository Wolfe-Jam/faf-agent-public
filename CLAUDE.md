<!-- faf: faf-agent | Python | mcp-server | The Voice of FAF — format-grade MCP -->
<!-- faf: claim=project.faf | score=100 | family=FAF | siblings=README.md,Soul.md | iana=vnd.faf+yaml,vnd.fafm+yaml -->

# CLAUDE.md — faf-agent (public About repo)

The public docs for `faf-agent-mcp`, the Voice of FAF: an MCP server that cites the FAF spec on every answer, or refuses. The source code is private. The current release is 0.1.4 on PyPI (`uvx faf-agent-mcp`).

- **Start with:** `project.faf`, then `Soul.md` (the voice contract) and `skill/SKILL.md` (how to use the tools).
- **Tools:** `ask` answers with a citation and needs an `XAI_API_KEY`. `cite` returns the spec section and needs no key. `etch_memory` and `recall_memory` use mcpaas.live and need an `MCPAAS_API_KEY`. `validate_faf` and `score_faf` point to faf-cli in 0.1.4.
- **Don't edit here:** `agent.fafa`, `fafipedia.fafi` and `substrate.fafi` are published from the source repo.
- **The `.fafa` spec** lives in [Wolfe-Jam/faf](https://github.com/Wolfe-Jam/faf/blob/main/AGENT-FORMAT.md).

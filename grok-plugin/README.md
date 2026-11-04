# Scholar Sidekick — Grok Build plugin

Citation-integrity tools for [Grok Build](https://x.ai/news/grok-plugin-marketplace):
catch AI-fabricated citations, check retraction and open-access status, and turn
scholarly identifiers (DOI, PMID, PMCID, ISBN, arXiv, ISSN, ADS bibcode, WHO IRIS
URL) into formatted citations or bibliography files.

## Install

```bash
grok plugin install scholar-sidekick --trust
```

Or type `/marketplace` in Grok Build, find **scholar-sidekick**, and press `i`.

## What it ships

| Component | Path | Purpose |
|---|---|---|
| MCP server | `.mcp.json` | Connects the hosted Scholar Sidekick MCP server |
| Skill | `skills/scholar-sidekick/SKILL.md` | Tells the agent when to use each tool (e.g. call `verifyCitation` before calling a citation genuine just because its DOI resolves) |

No hooks, commands, agents, scripts, or local executables. Nothing runs on your machine.

## Network endpoints and credentials

- **Endpoint:** `https://scholar-sidekick.com/api/mcp` (streamable HTTP MCP). This is the only host the plugin talks to.
- **Credentials:** none. The anonymous free tier needs no account, no API key, and no OAuth.
- **Tools** (all read-only, no side effects): `verifyCitation`, `auditBibliography`, `checkRetraction`, `checkOpenAccess`, `resolveIdentifier`, `formatCitation`, `exportCitation`.
- **Data sent:** only the identifiers and claimed citation details you pass to a tool. The server resolves them against public scholarly sources (Crossref, DataCite, PubMed/NCBI, arXiv, Unpaywall, and others). Privacy policy: https://scholar-sidekick.com/legal/privacy

## Links

- Homepage: https://scholar-sidekick.com/mcp
- Source: https://github.com/mlava/scholar-sidekick-mcp (this folder: `grok-plugin/`)
- Licence: MIT

The skill in this folder is a copy of `skills/scholar-sidekick/SKILL.md` at the repo
root; `test/plugin-parity.test.ts` keeps the copies identical.

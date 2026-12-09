# safetocall-plugins

Claude Code plugin marketplace for SafeToCall (by The Seam Sage).

```
claude plugin marketplace add AvrahamAdvisory/safetocall-plugins
claude plugin install safetocall@safetocall
```

| Plugin | What it does |
|---|---|
| `safetocall` | Read-only check of an EVM contract before you send a transaction: recent upgrade, queued timelock change, who can change it. Not an audit; lists not_checked[]. |

Response time: already-seen or watched contracts: warm p95 under 2 s; a brand-new contract or token: cold p95 under
25 s. The remote MCP is free and limited (10 checks per minute and 30 per day per IP, 500 per day in total).

The same skill works with other agents through the Agent Skills CLI (skills.sh); `skills.sh.json` points it at
`plugins/safetocall/skills`:
```
npx skills add AvrahamAdvisory/safetocall-plugins --skill check-before-send
```

Layout:
```
.claude-plugin/marketplace.json
plugins/safetocall/.claude-plugin/plugin.json
plugins/safetocall/.mcp.json
plugins/safetocall/skills/check-before-send/SKILL.md
plugins/safetocall/logo.png
skills.sh.json
```
No install scripts, no hooks, no executables. Releases are signed tags; SHA-256 of each release archive is published
on https://safetocall.xyz/docs.

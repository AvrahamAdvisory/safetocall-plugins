# SafeToCall plugin for Claude Code

Read-only check of an EVM contract before you send a transaction: recent upgrade, queued timelock change, who can
change it. Not an audit; lists not_checked[].

## What it adds
- MCP server `safetocall` (remote, streamable HTTP: `https://safetocall.xyz/mcp`, no account) with one read-only
  tool `check_contract_before_send(chain_id, address)` (annotations: readOnlyHint=true, destructiveHint=false,
  idempotentHint=true, openWorldHint=true). Free and limited: 10 checks per minute and 30 per day per IP, 500 per
  day in total.
- Skill `check-before-send`: how to call the tool and how to read the answer (`no_flags_found` / `caution` / `stop`,
  `unknowns[]`, `not_checked[]`, the token section, the EIP-191 `signature` and `/v1/verify`).

Network: the plugin only talks to `safetocall.xyz`. It does not sign, send or approve transactions, and it does not
read wallet files or keys.

## Install
```
claude plugin marketplace add AvrahamAdvisory/safetocall-plugins
claude plugin install safetocall@safetocall
```

## What the answer means
`no_flags_found` = none of the checks that ran raised a flag, nothing more. Not an audit, not a scam/phishing scanner,
not financial advice. Unknown facts are `null` with a reason in `unknowns[]`.

Docs: https://safetocall.xyz/docs - Security reports: privately via GitHub (Security tab of AvrahamAdvisory/safetocall-plugins)

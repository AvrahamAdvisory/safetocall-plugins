# safetocall-diff-review

A Copilot plugin with one skill, `review-diff-contract-addresses`, and one read-only MCP server.

Ask Copilot to review the current branch for new contract addresses. The skill:

1. diffs the branch against its base (`git merge-base`, `git diff`, plus untracked files) and lists every EVM
   address on an added line, with file and line;
2. sets aside the zero address, placeholders, moved or reformatted addresses, test fixtures and comments, each
   with a reason;
3. works out the chain of each address from the code and config around it (chain ids, parent keys, file paths,
   variable names, the project's network config) and asks when there is no hint or the hints disagree;
4. checks each chain and address with the MCP tool `check_contract_before_send`;
5. reports one table (address, chain and how it was decided, where, verdict, top reason, how many items were not
   checked), then the rows that need a human look and the addresses it did not send.

It never edits an address, never approves or blocks a merge, and never signs or sends a transaction. It does not
call any address "safe"; a `no_flags_found` verdict means no flag in the checks that ran. It is not an audit.

At the end it can add the GitHub Action [`safetocall/pr-contract-check`](https://github.com/safetocall/pr-contract-check)
(MIT) to run the same check on every pull request. It writes the workflow file when you agree, not before.

## Install

Copilot CLI, from this repository:

```
copilot plugin install AvrahamAdvisory/safetocall-plugins:plugins/safetocall-diff-review
```

The skill alone, for any Agent Skills host:

```
gh skill install AvrahamAdvisory/safetocall-plugins plugins/safetocall-diff-review/skills/review-diff-contract-addresses
```

## Network and data

- MCP server `safetocall`: `https://safetocall.xyz/mcp` (streamable HTTP, no account), one read-only tool.
- Sent per check: the chain id and the address. Nothing from the repository, the diff or file names.
- Git commands are read-only (`merge-base`, `diff`, `ls-files`; `fetch` when the base branch is missing).

## Limits of the free answer

Without a key the MCP returns a condensed answer: the verdict, the reason and what was not checked. That is enough
to sort the addresses, but the facts behind a `caution` or `stop` (implementation, last code change, who can change
the contract, queued changes, evidence links) are in the full answer. To get it, send an API key as
`Authorization: Bearer <key>` on the MCP connection (a free developer key, 100 checks a day, or a check-pack key),
or use the pay-per-call HTTP route. The skill tells you this and leaves the choice to you; it never creates a key
or pays. Field meanings and the key and HTTP routes: https://safetocall.xyz/llms.txt.

The keyless tier allows 10 checks a minute and 30 a day per IP; the skill asks before more than 10 checks.

## Source

The same skill is in [`skills/review-diff-contract-addresses`](../../skills/review-diff-contract-addresses) at the
repository root, which other agents' plugin manifests use. Both copies are kept identical. License: MIT.

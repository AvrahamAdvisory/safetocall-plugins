---
name: check-before-send
description: Reads one EVM contract with SafeToCall and explains the answer - recent code change (proxy upgrade), queued timelock change and its ETA, and who can change the contract (single key, multisig, timelock). Useful when the user asks whether a contract changed recently, has a pending change, or who controls it, or wants this information before sending a transaction to it. Read-only. Not an audit; the answer lists what it did not check in not_checked[].
license: MIT
compatibility: Needs network access to https://safetocall.xyz, or the SafeToCall MCP tool check_contract_before_send.
metadata:
  author: The Seam Sage
  version: "0.1.1"
  homepage: https://safetocall.xyz/docs
---

# Check a contract with SafeToCall

SafeToCall answers three questions about one EVM contract: did its code change recently, is a change queued
against it (timelock) and when can it execute, and who can change it. It is read-only and it does not send,
sign or approve anything. It is not an audit and not a scam/phishing scanner.

Supported chains: 1 Ethereum, 8453 Base, 42161 Arbitrum One, 10 Optimism, 137 Polygon, 56 BSC, 4663 Robinhood Chain.

## When to use

- The user asks whether a contract changed recently, has a queued change, or who can change it, or wants that
  information before sending a transaction to it.
- Response time: already-seen or watched contracts: warm p95 under 2 s; a brand-new contract or token: cold p95
  under 25 s. Allow at least 30 s before treating a call as failed. A timeout is no answer: say that no verdict was
  obtained; never report it as `no_flags_found`.

## Getting the answer

1. You need a `chain_id` (number from the list above) and the contract `address` (`0x` + 40 hex characters).
   If either is missing or ambiguous, ask the user.
2. If the MCP tool `check_contract_before_send` is available, call it with `chain_id` and `address`.
   The remote MCP server (`https://safetocall.xyz/mcp`, streamable HTTP, no account) is free and limited:
   10 checks per minute and 30 per day per IP, 500 per day in total. When a limit is reached the tool returns an
   error that says so; tell the user, do not retry in a loop.
3. Otherwise use the HTTP API:
   - Free demo answers: `GET https://safetocall.xyz/v1/sample` and `GET https://safetocall.xyz/v1/sample/{chain_id}/{address}`
     (demo addresses only).
   - Full answer: `GET https://safetocall.xyz/v1/contract/{chain_id}/{address}?days=7` (`days` 1-365, the only query
     parameter). This endpoint is paid per call over x402. Without payment it returns HTTP 402 with the price and
     payment details. Show those to the user; a payment happens only if the user's own x402 client or wallet is set
     up to pay and the user agrees.
   - Free tier and its signed header: `GET https://safetocall.xyz/v1/free-tier`.
   - HTTP 400 = bad address, unsupported chain, `days` out of range or an unknown query parameter (not charged).
     HTTP 503 = data lookup failed (not charged).

## Reading the answer

- `verdict` is one of `no_flags_found`, `caution`, `stop` (schema `safetocall/v0.2`).
  - `no_flags_found`: none of the checks that ran raised a flag. It is not a statement that the contract is safe.
  - `caution`: for example code changed within the window, authority ends in a single key (EOA), source not verified,
    a queued change exists, a key fact is unknown, or (for a token) a token check did not run or did not pass.
  - `stop`: for example a queued code/permission change can execute now or within 48 h, the code changed less than
    24 h ago, an upgradeable contract runs unverified code, or (for a token) the simulated sell fails or a tax is
    above 10 %.
- `reason` is one line; `verdict_signals[]` lists every signal that set the verdict (stop reasons first). Both are
  texts for people and can be reworded: decide on the `verdict` word only.
- `checked_at_block` and `evidence[]` (`{label, what, url}` explorer links) show where the facts came from.
- `control.authority_leaves[]` shows who can change the contract and how (EOA, Safe multisig with threshold,
  timelock with delay, governor, or a contract SafeToCall cannot classify).
- `pending_changes.operations[]` lists queued timelock operations with ETA and live status.
- `token` (ERC-20 only): owner powers, pools, liquidity and who can pull it, a simulated buy/sell. A token answer is
  `no_flags_found` only if `token.checks_passed` is true; `token.checks_not_passed[]` says which checks did not run
  or pass.
- `unknowns[]` lists facts that could not be determined, with the reason. Unknown is not the same as "no".
- `not_checked[]` is always present and never empty: what this answer did not check.
- `signature` (EIP-191) is added last. Anyone can check it with `POST https://safetocall.xyz/v1/verify` (the whole
  answer; also detects an edited body); the service address is at `GET /v1/signer`.
- Before acting on an answer, look at `signed_at` in `signature.message`: use an answer that was signed at most 10 minutes
  ago, for the chain and address you asked about. An older, changed or unsigned answer is no answer: ask again. A `stop` counts
  in any case.

## Reporting it to the user

- Quote the verdict word as returned and the one-line reason, then the facts that matter for the user's question.
- Mention `unknowns[]` and `not_checked[]` when they are not empty.
- Do not describe the contract as "safe". Do not present the answer as an audit.
- The decision to send a transaction stays with the user.

More detail on the answer fields: [references/answer-fields.md](references/answer-fields.md).

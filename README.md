# BURHAN — Three-Minute Evidence Challenge

A small, reproducible challenge for three BURHAN MCP/KAE evidence-integrity properties.

## Start here

Read **[THREE_MINUTE_EVIDENCE_CHALLENGE.md](THREE_MINUTE_EVIDENCE_CHALLENGE.md)** for prerequisites, exact commands, expected results, and limitations.

The challenge covers:
1. Untrusted input is not promoted into canonical memory.
2. Client-supplied trust and lineage fields are rejected.
3. Opposing signed evidence for the same claim and scope is preserved as `CONFLICT`.

## Demo video

The demonstration video will be added to this repository as a separate MP4 asset. Until it appears in the repository, use the written challenge above as the authoritative run guide.

## Requesting evaluation access

This repository contains no production credentials, bearer tokens, private keys, or user data.

The remote MCP deployment is currently documented as **single-tenant**. Multi-user trials are **not currently open**. Do not reuse or share a production bearer token.

If you want to be considered for a future isolated evaluation, open a GitHub Issue describing your intended test environment and use case. A request is not an access grant. Any evaluation access must wait until a dedicated tenant boundary, isolated credentials, and cross-tenant isolation tests have been implemented and verified.

## Important scope

These are reproducible local tests, not a penetration-test report, production security certification, or proof of multi-tenant isolation. Ed25519 verifies the configured issuer and signed manifest; it does not prove the underlying claim is true.

See the challenge document for the recorded local baseline and precise limitations.

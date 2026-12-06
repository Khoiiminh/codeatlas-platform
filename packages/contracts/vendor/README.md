# Vendored engine contract artifact

| Field | Value |
|---|---|
| File | `codeatlas-contracts-0.1.0.tgz` |
| Package | `@codeatlas/contracts` 0.1.0 (contract 0.1.0, protocol 0.1) |
| Source | `codeatlas-engine`, `packages/contracts` (`npm pack`), from the FND-03 change |
| SHA-256 | `f70f685abeee534f2d111335ba35147b35b7aa23d402a91872a0bc718a654d6c` |

This is the immutable, versioned contract artifact the platform pins (ADR-0009 rule 2). `packages/contracts/package.json` installs it under the private alias `codeatlas-engine-contracts`, and `src/index.ts` re-exports it as `@codeatlas/contracts`. `pnpm-lock.yaml` records its integrity hash. Never edit the tarball or copy schema files out of it.

**Reproduce:** check out the engine at the same change, then run `cd packages/contracts && npm ci && npm pack`. The tarball is byte-identical: line endings are fixed by `.gitattributes`, and npm uses fixed timestamps.

**Update** (until registry releases arrive with DIST-01):

1. Take the `codeatlas-contracts-<commit>` artifact from the engine's CI run on `main`, never from a pull request, or run `npm pack` yourself on that commit. Its SHA-256 must equal the one that run's `contracts` job printed.
2. Put the new `codeatlas-contracts-<version>.tgz` here and delete the old one.
3. Update the `file:` path in `packages/contracts/package.json`, then run `pnpm install`.
4. Update this table, then run `pnpm typecheck` and `pnpm check:architecture`.

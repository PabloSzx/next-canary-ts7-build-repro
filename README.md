# Reproduce latest Next.js canary TypeScript 7 build failure

Minimal reproduction for `next build` failing when `typescript@7.0.2` is installed as `typescript`.

## Versions

- Next.js: `16.3.0-canary.81`
- TypeScript: `7.0.2`
- Package manager: Bun

## Reproduce

```bash
bun install --frozen-lockfile
CI=1 bun run build
```

Expected: Next.js builds successfully or reports a clear TypeScript 7 compatibility message.

Actual: Next.js compiles successfully, prints `Skipping validation of types`, then exits with code 1 during TypeScript setup even though `typescript@7.0.2` is installed.

Without `CI=1`, Next.js attempts to auto-install `typescript` with another package manager, which mutates the install instead of surfacing the incompatibility.

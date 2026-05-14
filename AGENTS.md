# AGENTS.md

## Cursor Cloud specific instructions

This is a client-side only Vite + TypeScript + PixiJS game (no backend, no database, no env vars needed).

### Services

| Service | Command | Port |
|---------|---------|------|
| Vite dev server | `bun run dev` | 5173 |

### Key commands

See `package.json` scripts and `CONTRIBUTING.md` for the full list. Summary:

- **Lint**: `bun run lint` (Biome)
- **Type check**: `bun run check` (tsc --noEmit)
- **Unit tests**: `bun run test` (Vitest)
- **E2E tests**: `bun run test:e2e` (Playwright; requires `bunx playwright install --with-deps chromium` first)
- **Build**: `bun run build`
- **Dev server**: `bun run dev`

### Notes

- Bun must be on PATH. If not found, install via `curl -fsSL https://bun.sh/install | bash` and source `~/.bashrc`.
- The dev server binds to `127.0.0.1:5173` (not 0.0.0.0).
- No environment variables or secrets are required.
- The production build outputs to `dist/` and is a static site deployed to Vercel.

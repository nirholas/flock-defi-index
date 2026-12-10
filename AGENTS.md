# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

The Flock DeFi Index (FDI): a rules-based index of Solana DeFi tokens. `METHODOLOGY.md` is the rulebook in English, `src/methodology.ts` is the same rulebook as code, `src/screen.ts` applies it to Jupiter's live data, and `data/` holds every dated composition and screen. It is a specification and a screen, not a deployed fund. The engine it targets is [flock-protocol](https://github.com/nirholas/flock-protocol).

- Source: https://github.com/nirholas/flock-defi-index
- Language: TypeScript (strict), Node, vitest

## Repository layout

- `METHODOLOGY.md`, `src/methodology.ts`: the rules, written twice. Change both together.
- `src/screen.ts`, `src/jupiter.ts`, `src/propose.ts`: screen, market data client, launch or rebalance command printer
- `data/`: committed, dated outputs (`latest.json`, `screen-<date>.json`, `weights-<date>.json`, `proposals/<date>.json`)
- `site/`: static page that renders `site/data.json` against live prices (`npm run site`)
- `test/methodology.test.ts`: screening, liquidity adjustment, capping and rounding arithmetic
- `plugins/flock-defi-index/`: Claude Code plugin and skill

## Setup

```bash
npm install
```

## Commands

| Task | Command |
|---|---|
| test | `npm test` |
| typecheck | `npm run typecheck` |
| screen the live universe | `npm run screen -- --verbose` |
| print the launch or rebalance command | `npm run propose` |

Run the test and typecheck commands above before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Rules specific to this repository

- Every threshold is a named constant in `RULES` (`src/methodology.ts`). Do not hardcode a token list: the universe is Jupiter's verified set with the `defi` tag.
- Files in `data/` are dated records. Add a new dated file for a new run; do not edit an old composition.
- Treat unknown mint or freeze authority as not disabled. Do not relax the custody rules.

## Conventions

- TypeScript runs in strict mode; do not loosen `tsconfig.json` to make an error go away.
- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/flock-defi-index/issues
- Questions and ideas: https://github.com/nirholas/flock-defi-index/discussions
- Security issues: report privately at https://github.com/nirholas/flock-defi-index/security/advisories/new, never in a public issue.

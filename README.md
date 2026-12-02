# squad

An AI software squad built on [eve](https://eve.dev). Give it an idea and an orchestrator hands it to specialist subagents. They clarify the idea, write a spec, plan tickets, and build each ticket with tests, verification, and review. A retro runs after each milestone. You approve the spec, the stack, and the ticket list before any building starts.

The squad runs as a **sidecar**. This repo holds only the agent, and it works on the project folder named by `SQUAD_TARGET`. It writes its artifacts (spec, tickets, reports) to that project's `.squad/` folder. Each ticket is built on its own `squad/<ticket-id>-<slug>` branch. If GitHub is configured, the squad also opens a pull request for each ticket. It never pushes to `main` and never merges.

> `host` commands run as you, on your machine. Use the squad only on projects you trust it with.

## Getting started

Requires Node 24 and `ANTHROPIC_API_KEY` in `.env` or `.env.local`.

```bash
npm ci
cp .env.example .env.local   # then set SQUAD_TARGET
npm run dev:web              # web chat at http://localhost:3000 (or `npm run dev` for the terminal UI)
```

To track tickets as GitHub issues, set `SQUAD_GITHUB_REPO`, `GITHUB_TOKEN`, and optionally `SQUAD_GITHUB_PROJECT` in `.env.local`.

## Customize

- Each role's instructions and model live in `agent/subagents/<role>/`.
- The default Definition of Ready and Definition of Done are in `agent/sandbox/workspace/.squad/`.

## Commands

| Command             | What it does                                 |
| ------------------- | -------------------------------------------- |
| `npm run dev:web`   | Web chat and agent                           |
| `npm run dev`       | Terminal UI and agent                        |
| `npm run check`     | Dependency drift check, typecheck, and build |

Dependencies are pinned exactly. Upgrade one package at a time, then run `npm run check`.

See the [eve documentation](https://eve.dev/docs) for more.

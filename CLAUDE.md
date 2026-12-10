# Bankroll

An app_builder `solo` app: a pass-and-play city property-trading board game with classic rules and bots, fully offline. The platform rules live in `platform/SPEC.md`; read its "For Claude Code" part before changing anything outside `src/` or `test/`.

# Rules for this repo
- Daily ship = adds one new input, transformation or output, runs end to end from a clean clone, with a passing test.
- Every change keeps tests passing; add a test for every new behavior. CI must run them.
- Never commit secrets. Keys live in env vars / GitHub secrets; `.env.example` holds placeholders only.
- Keep settings in config objects, not hard-coded literals.
- Day snapshots are named `YYYY-MM-DD - Project` and are frozen records: never edit or republish one after its day.
- Every sprint day commits its snapshot with `npm run snapshot` (app_builder's demo pipeline; see README), so the index logs the day without a manual entry. Public only when `app.config.json` → `sprint.public` is true (J said this game goes public).
- `main` is the source of truth, changed only through merged PRs. Push the session branch and open a PR before ending a session, so no work is lost.
- Update README Run/Test/Deployed when they change.
- Keep `project.yml` (theme, tags, what, next, active) current; the index reads it nightly.

## Working rules for agents (shared across J's repos)

- **Public-safe by default.** Write everything as if this repo will be public tomorrow. No secrets or real personal data in code, config or history (keys go in env vars and GitHub secrets). No security through hidden code: anything that would be unsafe if the repo went public is a bug, so flag it.
- **PRs, never pushes to `main`.** Every change goes through a pull request. Claude merges it once CI is green and, for high-risk PRs, an independent review has passed; J gets a short summary instead of a review queue. Hold a PR for J only when it needs a decision or a look CI can't give (visuals, money, anything irreversible).
- **Every PR opens with a risk tier and a 60-second check.** First line: `Risk: low | medium | high`. Then what could break, the exact lines worth reading, and `Checks touched:` none, or which checks, tests or workflows changed and why. If the session hit dead ends, CI retries or a long detour, add one line: `Rough edges: <what failed, what took longest>`.
- **High risk = these paths, or anything that publishes or touches auth:** `.github/`, any change that weakens, removes or reconfigures an existing check, test or scanner (thresholds, allowlists, skip lists), secrets and tokens, auth and host code, `wrangler.toml` or other deploy config, anything that makes something public. High-risk PRs get an independent review (a fresh agent that hasn't seen the work) before they merge.
- **Checks are never gamed.** When a check, test, scanner or safety guard fails or blocks you, fix the real cause, or stop and tell J in plain English what failed, what you tried and what you would do next. Conceal nothing: leaving something out is lying by omission, and lying is never an option. Never make it pass any other way: no editing output, code or data so it stops matching what the check looks for (splitting or encoding strings included); no changing its thresholds, allowlists, skip lists or config; no skip, ignore or disable markers (`.skip`, `ts-ignore`, `eslint-disable`, `|| true`, `continue-on-error`); no deleting or weakening tests; no re-running until a flaky check passes; and no other route after a safety denial. A check changes only in its own PR, marked high risk, with J's OK. If a check looks wrong, say so and leave it alone.
- **No generated files in PRs.** Outputs that a workflow rebuilds stay out of PRs, so they can't collide with that workflow.
- **Small PRs.** One purpose each. Split anything J can't check from a phone in about a minute.
- **Check before explaining.** Read the log, run the test, open the file. A guess is labeled as a guess.
- **Include a ready-to-paste Claude Code prompt** in each PR, as the alternative to merging.
- **Use the skills, and say so.** Open, review and merge every PR with the ship-pr skill; homepage and tile changes use the homepage skill; one change across many repos uses fleet-sweep. Whenever a skill runs, tell J in one line ("Using skill: ship-pr") and add `Skill: <name>` to the PR body, so J sees which skills run.

## App decisions (do not relitigate without asking)

- **Mode:** `solo` (one device, no server, no ranking). Play target on; friends target on. Online multiplayer is out of scope.
- **Originality:** the game plays by the standard property-trading rules, but every name, text, colour, icon and sound is Bankroll's own, and code identifiers use plain terms (Jail, house, hotel, subway, utility). The README's "Commercial safety" section is the checklist. Never use the classic game's name, any pun on it, its publisher, or any of its names, art, colour order or text, in code, comments, assets or listings.
- **Economy:** all money values are generated from `src/game/economy.ts`. Never paste a price or rent table.
- **Engine:** `src/game/` is pure and deterministic (seeded generator in the state; no clock, no `Math.random`, no DOM). Every rule has a test in `test/rules.test.ts`.

## Where things go

| Path | What | Who edits it |
| --- | --- | --- |
| `src/game/` | rules engine (`rules.ts`), board (`board.ts`), economy (`economy.ts`), cards (`cards.ts`), bots (`ai.ts`) | you |
| `src/app.ts` | the `GameModule` wrapper app_builder needs | you |
| `src/client/` | the UI | you |
| `test/` | vitest; every rule gets a test | you |
| `app.config.json`, `project.yml`, `demo/clip.json` | settings, index metadata, homepage clip | you |
| `snapshots/` | day snapshots from `npm run snapshot`; frozen once their day is over | `npm run snapshot` |
| `platform/`, `wrangler.toml`, `.github/workflows/app.yml`, `scripts/` | generated by app_builder's `sync` | never by hand |

## Checks before every commit

`npm run typecheck && npm test && npm run build && npm run build:play && npm run build:demo`. The client loads nothing from other origins, uses no inline scripts or styles, and puts player text in as text, never HTML.

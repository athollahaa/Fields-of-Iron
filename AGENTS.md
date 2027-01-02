# Fields of Iron: rules for AI

Web game (PWA) for desktop. 2.5D single-player RPG, built with Godot.
Read docs/DECISIONS.md and docs/ROADMAP.md before starting work.

## Communication
- Discuss in a mix of Indonesian and English. All in-game text is in English.
- The user is a vibe coder: use simple words and explain technical terms briefly.
- Describe a change by what the player will notice before naming files or code.
- Every question comes with options, one recommendation, and the reason.

## Decisions
- If something is ambiguous, stop and discuss it. Do not guess. Silence is not approval.
- Do not decide anything listed under Open in docs/DECISIONS.md alone.
- Approval is per stage: show a plan, wait for approval, then do the whole stage.
- There is no tool budget. Use free-licence tools, and ask before using anything that needs a paid or restricted licence.
- Always ask before spending money, creating accounts, changing engine or hosting, deleting files or assets, rewriting Git history, or dropping a feature.
- When asked to explain ("jelaskan"), do not change or run anything. Explain in detail and wait for approval.
- Record each decision in docs/DECISIONS.md as soon as the user makes it.

## Honesty
- Say whether something was tested, and how. Never say it works when it was not run.
- Say when a tool is not connected, and give the steps to do it by hand.
- Check prices, free limits, licences, and version features at the official source, or say they are unverified.

## Release flow
- `main` = main server. `preview` = test server. Hosting is GitHub only.
- The AI commits and pushes to `preview`, then opens a Pull Request from `preview` to `main`.
- The AI never pushes to `main` and never merges. Only the user merges.
- Send the main server link once, when it first goes live. After that, every update ends with two links: test server and Pull Request.
- Never delete `preview`. Never commit passwords or API keys.
- This game is separate from `monsoon-line`. Do not mix their code, assets, or names.

## Commands
- Run: not set up yet
- Build: not set up yet
- Test: not set up yet

## Project layout
- `docs/GAME_CONCEPT.md`: the idea, core loop, and feeling
- `docs/PRD.md`: features and when each one is done
- `docs/DECISIONS.md`: what was agreed, and what is still open
- `docs/ROADMAP.md`: stages and progress
- `docs/PLOT.md`: characters and story
- `docs/ASET.md`: every asset, with its source and licence
- `assets/logo/`: logo and icon

Each fact lives in one file. Update the affected docs in the same update as the code.

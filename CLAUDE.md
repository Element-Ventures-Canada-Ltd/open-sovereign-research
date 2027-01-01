Handling: Unclassified — public

# CLAUDE.md

Instructions for AI coding agents working in this repository (open-sovereign-research). Human contributors: see CONTRIBUTING.md where present.

## What this repository is
The open tier (public) of an open research project on where a middle power can hold supply-chain and decision capability, and where it should partner or buy. It holds the Seam readings grid, evals and tools. Read `HANDLING.md`, `CONTRIBUTION-SCOPE.md` and `GOVERNANCE.md` before adding anything.

## Checks: run before the first push
```bash
pip install pyyaml
python3 tools/validate_readings.py
python3 tools/validate_evals.py
python3 -m unittest discover -s .github/scripts/tests
python3 .github/scripts/data_handling_guard.py changed_files.txt   # one changed path per line
```
`changed_files.txt` comes from `git diff --name-only origin/main...HEAD`.

## Content rules
- Real data first. Synthetic data only to build models or test, always labelled synthetic, never shown as actual. Missing means unknown.
- Every claim needs a dated source a reader can check. Write "evidence", "dated", "as reported"; never "prove", "proof" or "verified" about ownership or control.
- "Sovereign" is never an adjective of the company or the product. State checkable facts: who owns and controls it, whose law applies, where data goes, whether a buyer can leave.
- Say "jurisdiction of ownership and control" (the jurisdiction of the beneficial owners, layers deep), never incorporation alone.
- Write "Element Ventures (Canada) Ltd." in full. Say "lens", not "seat". Never write "offline" in outward copy.
- No credentials, tokens, keys or access details anywhere.
- Mapping only: who supplies what, dependencies, chokepoints. No technical data on how a component is designed, made, tested or performs.
- No client, programme, contract or internal codenames, no prices, no ratings or criteria, no closed-tier material. Use a one-line pointer (what it is, who holds it) instead.
- Never write the owner's private name. Use TLS or the GitHub login `TLS-sys`.
- Commit messages and PR text are public. The same rules apply to them.
- Every new or changed substantive file starts with `Handling: Unclassified — public` (or the marking `HANDLING.md` names).
- A reading states one posture (build, partner or buy), an intensity, a rationale and sources. A reading without sources does not merge.

## Git workflow
- Never commit or push to `main`; never force-push. One branch per change (`feature/`, `fix/` or `docs/`), one complete push per pull request.
- Author commits as the owner (GitHub `TLS-sys`); credit Claude with a `Co-Authored-By:` trailer. Do not use `--no-verify`.
- Open a pull request into `main` and fill in the PR template if there is one. Explain what changed and why in plain words first, then the technical detail. Never merge or approve a PR yourself.
- A path owned by `@TLS-sys` in `.github/CODEOWNERS` is red and needs the owner's approval: start the PR title with `[RED]` and list the red files at the top of the description. Do not split, rename or move files to land in the green zone.
- Never weaken, skip or bypass a check, the CLA, the red-zone gate or the owner-approval gate. Never sign the CLA for the owner.

## Stop and ask
Before anything irreversible (deleting files or branches, history rewrites, releases, deploys), touching a red path the owner did not name, adding a dependency or an outbound network call, or anything whose scope you are unsure about. If unsure whether something belongs here, leave it out and say so in the PR.

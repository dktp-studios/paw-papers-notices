# CLAUDE.md

## DKTP Studios GitHub rules (summary; full text: https://github.com/dktp-studios/.github/blob/main/CLAUDE-GITHUB-RULES.md)
- Use the `dktpstudios` gh account, and commit as `DKTP Studios <365095247+dktpstudios@users.noreply.github.com>` (set it with repo-local git config). Every change: issue → `claude/<issue>-<slug>` branch → draft PR → green CI → ready.
- Never push, force-push or rewrite history on `main`. Never merge, approve or auto-merge unless the user asks.
- Track every issue and PR in the org project "DKTP Apps": Status (Todo / In Progress / Done), Tier, Stack, phase milestone.
- Commits: plain-English imperative subject, no prefixes, Co-Authored-By trailer. Run the repo's checks first; never --no-verify.
- Never weaken CI or tests. Pin actions to SHAs, use least-privilege `permissions:`.
- Never commit secrets or generated native folders. Never change repo settings, visibility or collaborators.
- Ask first: merges, releases, deletions, new labels or milestones, GPL dependencies, anything that publishes or costs money.

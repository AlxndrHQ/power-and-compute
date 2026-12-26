# Power & Compute

## Shared context (read first)
This project's current state and decision log live in Google Drive, shared with Gemini:
**AI Collaboration › Claude Projects › Power & Compute**
- **Power & Compute · Summary**: what it is, links, current state, open items. Read before working; rewrite it in place when the state changes.
- **Power & Compute · Decisions**: newest-first log of what was decided and why. Add an entry (date · decision, then Why / Rejected / Revisit if / Decided by) whenever something is decided; never edit old entries.
- **Discussions/** and **Assets/** hold research, explanations, and archived copies of each look.
The folder's "00 Index" explains the system. Code stays here and on GitHub; the "why" lives in Drive.

## Working here
- Data and page edits: see `README.md`. After any data change run `python3 tools/build.py`, then `python3 tools/build.py --check`.
- A Claude task pushes data updates to `main` every Friday at 23:00 UTC. Run `git pull --rebase` before pushing.
- Links to keep working: the Master Index entry (`GROUPS` in `wealth-master-repo/index.html`), and the Semiconductor Earnings stack-flow link (`src/components/StackFlow.jsx` there).
- After pushing, check that https://alxndrhq.github.io/power-and-compute/ returns 200.

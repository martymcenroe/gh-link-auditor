# Implementation report: issue 493

Re-spell new-root lines by their reader (Ubuntu root where Ubuntu reads them).

- Tool: the rewrite tool with `--claude-md --respell`.
- Dry run before: `DRY RUN: 2 lines in 1 files would change; 67 lines kept; 0 CLAUDE.md lines; 3 share lines left as written`.
- Apply: `OK: 2 lines in 1 files rewritten; 0 CLAUDE.md lines; 3 share lines left as written`.
- Changed: `docs/runbooks/bulk-scan-kickoff.md`, lines 16 and 31 (`cd` lines in bash fences): the share spelling became `/home/mcwiz/Projects/gh-link-auditor`.
- Restored: none. No stays entry was needed: the files the first dry run on the local checkout had flagged are not on the default branch.
- Left as written by the tool: `.claude/project.json:4`, `CLAUDE.md:7`, `CLAUDE.md:18` (share spelling for a Windows-read label).
- Dry run after: `DRY RUN: 0 lines in 0 files would change; 67 lines kept; 0 CLAUDE.md lines; 3 share lines left as written`.

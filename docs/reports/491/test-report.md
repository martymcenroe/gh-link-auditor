# Test report: issue 491

Data-only change; no full suite run.

- `python3 -m json.tool .claude/project.json`: exit 0.
- `git grep -n wsl.localhost -- .claude/project.json`: prints only the `PROJECT_ROOT_WINDOWS` line (line 4).
- `git grep -n -e '"PROJECT_ROOT_WINDOWS": *"/' -- .claude/project.json`: prints nothing.
- `git diff --stat`: only `.claude/project.json`, 3 insertions, 3 deletions.
- `git grep -l "project.json" -- '*.py' '*.js' '*.mjs' '*.ts' '*.sh'`: no hits, so no code reads this file.

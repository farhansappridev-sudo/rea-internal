# Round 2 - Test steps

## 1. Open ERPNext and Edge

Run in PowerShell:

```powershell
cd "C:\Users\farha\Edaran Project\REA\rea-tests\app\erpnext"
docker compose -f pwd.yml up -d
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --remote-debugging-port=9222 --user-data-dir="C:\Users\farha\Tools\edge-debug-profile"
```

In that Edge window, open <http://localhost:8081> and log in: `Administrator` / `admin`.

## 2. Set permissions

Open `rea-tests\.claude\settings.json`. Replace everything with:

```json
{
  "enabledMcpjsonServers": [
    "rea"
  ],
  "permissions": {
    "defaultMode": "dontAsk",
    "allow": [
      "mcp__rea__list_browser_targets",
      "mcp__rea__inspect_web_page",
      "mcp__rea__capture_browser_scenario",
      "mcp__rea__capture_web_screenshot",
      "mcp__rea__export_web_scripts",
      "mcp__rea__export_evidence_bundle",
      "mcp__rea__inspect_analysis_view",
      "Skill(reverse-engineer-anything)",
      "Read(//c/Users/farha/Edaran Project/REA/.claude/skills/**)",
      "Read(//c/Users/farha/.claude/projects/c--Users-farha-Edaran-Project-REA-rea-tests/**)",
      "Edit(//c/Users/farha/Edaran Project/REA/rea-tests/03-documentation-demo/runs/round-2/test-runs/**)",
      "Bash(python 03-documentation-demo/tools/decode.py *)"
    ],
    "deny": [
      "PowerShell",
      "Artifact",
      "ArtifactComments",
      "ArtifactData",
      "mcp__claude_ai_Claude_Docs",
      "WebFetch",
      "WebSearch",
      "Agent",
      "Bash(docker *)",
      "Bash(wsl *)",
      "Bash(cat *)",
      "Bash(head *)",
      "Bash(tail *)",
      "Bash(less *)",
      "Bash(more *)",
      "Bash(ls *)",
      "Bash(dir *)",
      "Bash(tree *)",
      "Bash(find *)",
      "Bash(grep *)",
      "Bash(rg *)",
      "Bash(sed *)",
      "Bash(awk *)",
      "Bash(cut *)",
      "Bash(sort *)",
      "Bash(uniq *)",
      "Bash(diff *)",
      "Bash(stat *)",
      "Bash(file *)",
      "Bash(strings *)",
      "Bash(jq *)",
      "Bash(wc *)",
      "Bash(du *)",
      "Bash(git *)",
      "Bash(curl *)",
      "Bash(wget *)",
      "Read(//c/Users/farha/Edaran Project/REA/rea-tests/01-rea-initial-testing/**)",
      "Read(//c/Users/farha/Edaran Project/REA/rea-tests/02-rea-demo/**)",
      "Read(//c/Users/farha/Edaran Project/REA/rea-tests/app/**)",
      "Read(//c/Users/farha/Edaran Project/REA/rea-tests/03-documentation-demo/runs/round-1/**)",
      "Read(//c/Users/farha/Edaran Project/REA/rea-tests/03-documentation-demo/runs/round-2/analysis/**)",
      "Read(//c/Users/farha/.claude/projects/c--Users-farha-Edaran-Project-REA-rea-tests/*.jsonl)",
      "Read(//c/Users/farha/.claude/projects/c--Users-farha-Edaran-Project-REA-rea-tests/memory/**)",
      "Read(//c/Users/farha/.claude/projects/c--Users-farha-Edaran-Project-REA-rea-tests/0e763520*/**)",
      "Read(//c/Users/farha/.claude/projects/c--Users-farha-Edaran-Project-REA-rea-tests/6b66a808*/**)",
      "Read(//c/Users/farha/.claude/projects/c--Users-farha-Edaran-Project-REA-rea-tests/e4e10e8a*/**)",
      "Read(//c/Users/farha/.claude/projects/c--Users-farha-Edaran-Project-REA-rea-tests/989dc523*/**)",
      "Read(//c/Users/farha/.claude/projects/c--Users-farha-Edaran-Project-REA-rea-tests/4fe1a36d*/**)"
    ]
  }
}
```

Save.

## 3. Open Claude

1. Open a new Claude session in `rea-tests`.
2. Run `/mcp`. Check that `rea` is connected.

## 4. Run the test

Paste:

```text
Do Part 1 of 03-documentation-demo/runs/round-2/RUN.md as run <run name>.
```

If it stops partway, open a new Claude session in `rea-tests` and paste:

```text
Continue Part 1 of 03-documentation-demo/runs/round-2/RUN.md for run <run name>. Start from progress.md and coverage.md.
```

When it finishes, check that `03-documentation-demo\runs\round-2\test-runs\<run name>\` has:

- [ ] `evidence\` - bundles
- [ ] `findings\` - md files (context, cross-module, etc.)
- [ ] `screenshots\` - screenshots, if any
- [ ] `README.md` - Status is `Tested`

## 5. Run the analysis

1. Open a new Claude session in `rea-tests`.
2. Paste:

```text
Do Part 2 of 03-documentation-demo/runs/round-2/RUN.md for run <run name>.
```

When it finishes, check the same folder has:

- [ ] `master.md` - all business rules, in the format of `03-documentation-demo\preliminary\master-spec.md`
- [ ] `README.md` - Status is `Done`

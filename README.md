# Detection Engineering Practice: TryHackMe Detectmare Notes

Sigma rules and notes from working through the TryHackMe **<room name>** room on detection engineering. The scenario is a fictional APT21 intrusion; the rules practice writing, tuning, and reviewing detections as code.

> This is a study repo. The rules are exercise material, not production detections, and the APT21 scenario comes from the room, not from real incident data.

## Source

- Room: <room name> on TryHackMe: <room URL>
- Scenario, log samples, and task descriptions belong to TryHackMe. This repo contains my own rule write-ups and notes only.

## What I Practiced

| Rule | ATT&CK | Log source |
|------|--------|------------|
| Office Application Spawning Script Interpreter | T1204.002, T1059 | process_creation |
| Rundll32/Regsvr32 Execution from User-Writable Path | T1218.010, T1218.011 | process_creation |
| Suspicious LSASS Handle Access | T1003.001 | process_access (Sysmon EID 10) |
| Pass the Hash via Seclogo Logon | T1550.002 | Security EID 4624 |
| Ingress Tool Transfer via LOLBins | T1105 | process_creation |
| Archive Utility Compressing CAD Files | T1560.001, T1074.001 | process_creation |

## Lessons Learned

- `contains` lists are OR by default; use `|contains|all` when every value must match.
- Don't put `*` inside `contains` values, since Sigma adds wildcards itself.
- Filters can silently over-suppress if they are written as OR lists.
- A filter on a field the selection never matches (for example `Image` for a different binary) can never fire.
- Titles and descriptions should only claim what the logic detects. Actor names are context, not detection.
- Tag the tactic and the technique, and make sure both match the behavior.

## Validation

```bash
pip install sigma-cli yamllint
yamllint rules/
sigma check rules/
```

## Commit Style

Conventional Commits, one commit per rule, with the ATT&CK ID in the subject or body, for example `feat(sigma): add suspicious LSASS handle access detection rule`.
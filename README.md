# contoso-agent-alm

Demo repo for the **Agent Lifecycle to GitHub** training: treat a Copilot Studio agent (Contoso HR Helper) like code.

```
repo/
├─ .github/workflows/  # export, validate, deploy
├─ solutions/          # agent solution, unpacked
├─ settings/           # per-environment deployment settings
└─ docs/               # runbooks
```

| Workflow | Trigger | What it does |
|---|---|---|
| 1 - Export solution from Dev | manual | Exports from Contoso-Dev, unpacks, opens a PR |
| 2 - Validate pull request | every PR | Packs managed + unmanaged as a quality gate |
| 3 - Build and deploy | merge to main | Imports managed into Test, then waits for approval before Production |

Auth uses OIDC federated credentials, so there's no client secret anywhere. See `docs/runbook.md`.

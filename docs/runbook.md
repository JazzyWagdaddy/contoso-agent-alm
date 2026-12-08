# Release runbook: Contoso HR Helper

## Environments

| GitHub environment | Power Platform environment | Access group | Gate |
|---|---|---|---|
| dev | Contoso-Dev (sandbox) | Contoso-Agent-Makers | none |
| test | Contoso-Test (sandbox) | Contoso-Agent-Testers | automatic on merge |
| production | Contoso-Prod (production) | Contoso-Agent-Makers | required reviewer |

## Identity

- Service principal: `contoso-agent-alm-github` (Entra app registration).
- Auth: OIDC federated credentials, one per GitHub environment. **No client secret exists.**
- Application user with System Administrator in all three Dataverse environments.
- GitHub secrets: `CLIENT_ID`, `TENANT_ID` (repository), `ENV_URL` (per environment).

## The flow

1. Make the change in **Contoso-Dev** (never in Test or Prod).
2. Run **1 - Export solution from Dev**. It opens a pull request with the unpacked diff.
3. **2 - Validate pull request** runs on the PR. Don't merge on red.
4. Merge. **3 - Build and deploy** imports the managed solution into Test.
5. Test the agent in Contoso-Test.
6. Approve the **production** deployment in the Actions run (required reviewer).

## After every deploy (not solution-aware)

- [ ] Application Insights settings
- [ ] Authentication settings
- [ ] Direct Line / web channel security
- [ ] Channel connections (Teams, M365 Copilot)
- [ ] Sharing permissions

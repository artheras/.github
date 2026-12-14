# Choose a repository and verify it locally

A local verification run does not deploy anything. Use the named repository's
README for current install options. Allow package downloads when installing;
then use fixtures, mock accounts or a disposable repository for the checks below.

| Repository | Responsibility | First useful check |
| --- | --- | --- |
| [aria-code](https://github.com/artheras/aria-code) | Primary terminal app, local/provider model configuration, file and command approval | After installing, run `aria --version`. Try a harmless change in a throwaway repository, inspect its diff, and decline the first write request to practice the approval flow. Model-backed tasks require a configured provider even though the CLI starts without one. |
| [Aria Code browser demo](https://aria-code-web.vercel.app/#demo) | Public interactive walkthrough, not an API or source repository | Run `python3 -m http.server 4173 --bind 127.0.0.1 --directory dist` and try Request → Diff → Approve → Tests. The site uses an illustrative task and does not call a model. |
| [financial-service](https://github.com/artheras/financial-service) | Read-only financial calculations, disclosure evidence and optional source connectors | Install in its own Python environment. Start the stdio server and call `financial_service_info`, then use supplied figures with `financial_analyze_statements`. No model key needed, and leave networking and broker access off for the first check. |
| [skills](https://github.com/artheras/skills) | Portable domain workflows, examples and scripts; not a hosted runtime | After installing the package run `aria-skills doctor`; then run the point-in-time demo in the organization profile. Installing a skill does not grant the host any connector permissions. |
| [evals](https://github.com/artheras/evals) | Public fixtures, graders and run summaries | Run `aria-evals validate` after installing; validation checks the catalog, not model performance. Treat public tasks as regression examples, not a blind benchmark. |
| [aria-plugins](https://github.com/artheras/aria-plugins) | Install manifests and client configuration for Finance, Commerce and Creative Media | Start with the Finance README or the Creative Media test instructions. Commerce Sandbox and live payment access are different; no payment, checkout or other live account is required to verify a local installation. |
| [arthera-doc-studio](https://github.com/artheras/arthera-doc-studio) | Creates Office documents and runs formula/visual QA | Use `doc_studio_capabilities` first. Create an XLSX in a scratch directory, then check whether the formula audit actually ran; LibreOffice and Poppler are separate optional prerequisites for the relevant QA. |
| [career-service](https://github.com/artheras/career-service) | Job feed ingestion, matching and local application tracking | Import a synthetic JSON or Atom feed through MCP, then restart and confirm the tracked application remains in the configured workspace. Do not test with a real résumé unless needed. |
| [erp-service](https://github.com/artheras/erp-service) | Read-only warehouse analysis and inventory planning | Install through its package entry point and run `erp-service-mcp --help`. Use a fixture to check one reorder recommendation and confirm that missing history is not treated as zero demand. |
| [healthcare-service](https://github.com/artheras/healthcare-service) | Public-literature workspace; not a clinical-record or diagnosis system | Use a new project directory and run its local MCP tests without network or patient data. Verify a draft persists after restart and a separate project cannot see it. |
| [aria-live-studio](https://github.com/artheras/aria-live-studio) | Twitch stream dashboard, approvals and OBS overlay | On a disposable clone, run `npm ci`, `npm test` and `npm run build`. Use the mock workflow before connecting Twitch. Running or testing locally does not require a hosting provider. |
| [.github](https://github.com/artheras/.github) | Organization profile, repository map and contributor guidance | Read the profile links and keep this table in sync with repository names and entry points. This repository hosts no application service. |

> For open-source publication, dataset ownership and release-gating holdouts, see [evaluation and training boundaries](evaluation-data-boundaries.md).

## Preserve the boundaries between repositories

- **Skills** describe how to do a task; the host supplies permissions.
- **Plugins** connect clients to a tool; service repos own their calculations and output contracts.
- **Evals** checks repeatable behavior. A test that didn't run, or a pair of runs
  with different settings, should not be presented as a pass or a comparison.
- **Aria Code and Live Studio** are user surfaces. Review and approval belong
  at the boundary where a proposed action would affect a project or account.

When changing a public service interface, update the consuming examples,
the relevant contract and the fixture tests. Record exactly which entry point
you ran and what required mock data, a provider key, or a local binary.

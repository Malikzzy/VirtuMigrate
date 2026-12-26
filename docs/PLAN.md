# VirtuMigrate: build plan

| Link | Address |
|---|---|
| Code | https://github.com/Malikzzy/VirtuMigrate (public) |
| Tasks and pipelines | https://dev.azure.com/malikrubio/VirtuMigrate |
| Editor | VS Code in the browser, through GitHub Codespaces |

## 1. Objective

Build a .NET and Blazor tool that moves a client from Google Workspace to Microsoft 365. It finds problems before the migration, and a person approves the fixes.

| From | To |
|---|---|
| Gmail | Outlook |
| Google My Drive | OneDrive |
| Google shared drives | Document libraries in one SharePoint site |

**Features:** pre-check, issue resolver, filters, client report.

**Out of scope for now:** MCP server, SQL database, calendars, contacts, SharePoint permissions, Google Forms and Sites.

## 2. Design rules

1. Google access is read-only. Clean names are applied only when writing to Microsoft 365.
2. C# code moves the data. The AI agent only suggests fixes, and a person approves them.
3. All logic lives in `VirtuMigrate.Core`. Blazor and the worker call it.
4. Storage goes through one interface, `IMigrationLog`, so SQL can replace it later.
5. Every item has a saved state, so a stopped migration can resume:
   `Discovered -> NeedsReview -> Ready -> Copying -> Copied -> Verified` (or `Skipped` / `Failed`)

## 3. Tools

| Job | Tool |
|---|---|
| App and background worker | .NET 10 and Blazor, on Azure App Service (Linux B1) |
| Migration log | Azure Table Storage (Azurite when running locally) |
| Error log | Application Insights |
| Secrets | Azure Key Vault |
| Google | Drive API and Gmail API |
| Microsoft 365 | Microsoft Graph for files, MailKit over IMAP for mail |
| Resolver agent | Microsoft Agent Framework |

**Azure limit: $30 a month.** Expected: about $15, or $23 with the agent. Put everything in one resource group. Set budget alerts at 50%, 80% and 100%; they send emails but do not stop spending. Nothing in Azure costs money before T-12.

## 4. GitHub and Azure DevOps

| Where | What it does |
|---|---|
| **Azure Boards** | The task list. One work item per task. This is the only place task status is kept. |
| **GitHub** | Code, pull requests, and security scans (CodeQL, secret scanning, Dependabot) |
| **Azure Pipelines** | Builds and tests every pull request, then deploys to Azure |

**How a task moves**

1. The work item is created in Boards, for example 12.
2. The orchestrator agent creates a GitHub issue with `AB#12` in the description, and hands it to the right agent.
3. The pull request description says `Fixes AB#12`. Merging to `main` [resolves the work item](https://learn.microsoft.com/en-us/azure/devops/boards/github/link-to-from-github).
4. Azure Pipelines deploys `main` to the lab. Production needs a manual approval.

**Setup notes**

- The free tier covers [5 users and 1,800 build minutes a month](https://azure.microsoft.com/pricing/details/devops/azure-devops-services/). [Link an Azure subscription](https://learn.microsoft.com/azure/devops/pipelines/licensing/concurrent-jobs) to the organization to turn on the free minutes.
- Connect Pipelines to Azure with workload identity federation, so no password is stored.

## 5. AI team, all in GitHub Copilot

Each agent is a file in `.github/agents/`. The shared rules are in `AGENTS.md`.

| Agent | Team role | Model | Does |
|---|---|---|---|
| `orchestrator` | Team lead | Claude | Hands out tasks and checks results. Start here. |
| `planner` | Planner | Claude | Splits a phase into small tasks |
| `designer` | UX | Gemini | Writes `docs/DESIGN.md` and HTML mock-ups |
| `coder` | Feature Dev and DevOps | GPT | Builds one task with tests, opens a pull request |
| `reviewer` | Code review and QA | Claude | Checks the pull request against the task |

Malik approves plans and spending, and is the only one who merges.

```mermaid
flowchart LR
  M[Malik] --> O[orchestrator]
  O --> P[planner]
  O --> D[designer]
  O --> C[coder]
  C --> R[reviewer]
  D --> R
  R -- problems --> O
  R -- ready --> G{Malik merges}
```

**Where to run them**

| Where | Use it for |
|---|---|
| Codespace, Copilot chat | The full loop. Pick `orchestrator`, and it calls the others. |
| GitHub.com, on an issue | One task. Assign Copilot, pick `coder`, and choose the model there. |

**Rules**

- One task, one branch, one pull request.
- After two failed attempts, the task goes back to the planner.
- Agents share work through issues and pull requests, not pasted chat.
- Malik merges only what he can explain.

**Plan and cost**

- A paid Copilot plan is needed to choose models. It is separate from Codespaces. [Pro is $10 a month](https://docs.github.com/en/copilot/get-started/plans) and covers the models set in these files.
- Claude Opus and Fable need Pro+, at $39 a month. To switch, change the `model:` line.
- Every agent the orchestrator calls uses AI credits, so small tasks save money.

## 6. Tasks up to the first demo

| Task | What | Owner | Needs | Done when |
|---|---|---|---|---|
| T-01 | Codespace and starter solution | Malik | - | `dotnet test` runs in the browser |
| T-02 | Link the Azure DevOps project to the GitHub repository | Malik | - | A commit with `AB#<id>` shows on its work item |
| T-03 | Azure Pipeline for pull requests, GitHub security scans on | Malik | T-01, T-02 | A failing test blocks the merge |
| T-04 | Test Google and Microsoft 365 accounts with messy sample data | Malik | - | Every name in section 9 exists in Google |
| T-05 | `NameCleaner` | Malik, by hand | T-01 | Rows 1 to 12 pass |
| T-06 | `DuplicateResolver` | Malik, by hand | T-05 | Rows 13 and 14 pass |
| T-07 | Screens: New project, Scan, Issues, Report | `designer` | - | Malik approves the design |
| T-08 | `IMigrationLog` with Table Storage | `coder` | T-01 | 1,000 items save and reload |
| T-09 | Read-only Google Drive scanner | `coder` | T-01, T-04 | Lists every lab file |
| T-10 | Pre-check: scan, apply rules, save issues | `coder` | T-06, T-08, T-09 | Finds every planted problem |
| T-11 | Blazor pages from the design | `coder` | T-07, T-10 | Scan, edit and bulk approve work |
| T-12 | Azure budget, resources and deploy pipeline | `coder`, Malik approves | T-03, T-11 | Merging to `main` updates the live site, which requires sign-in |
| T-13 | Demo to the team | Malik | T-12 | Feedback is in Boards |

## 7. Tasks after the demo

The planner refines these when each phase starts.

| Task | What | Owner | Needs | Done when |
|---|---|---|---|---|
| T-14 | Agent that suggests fixes the rules cannot | `coder` | T-11 | Suggestions show on the Issues page and nothing applies without approval |
| T-15 | Score the agent on 30 awkward names | `reviewer` | T-14 | A score and a list of wrong answers |
| T-16 | Copy My Drive files to OneDrive | `coder` | T-10 | Lab files arrive with approved names and original dates |
| T-17 | File filters: folder, type and date | `coder` | T-16 | Filtered files stay behind and are listed |
| T-18 | Stop and restart test | `reviewer` | T-16 | After a restart, every file is there exactly once |
| T-19 | Design the drive-to-library mapping page | `designer` | T-07 | The page has a mock-up |
| T-20 | Copy shared drives to mapped libraries | `coder` | T-16, T-19 | Two drives land in two libraries |
| T-21 | Copy Gmail messages to Outlook | `coder` | T-08, T-04 | Dates, read status, folders and attachments are right |
| T-22 | Mail filters with a preview count | `coder` | T-21 | Shows how many messages move and stay before the copy starts |
| T-23 | Run the mail copy twice | `reviewer` | T-21 | The second run adds no duplicates |
| T-24 | Client report: moved, renamed, skipped, failed | `coder` | T-20, T-21 | The report matches the migration log |
| T-25 | Security review before real client data | `reviewer` | T-24 | Problems are listed, worst first |
| T-26 | Production deploy with an approval step | `coder`, Malik approves | T-12, T-25 | Nothing reaches production without approval |
| T-27 | Pilot with one small migration | Malik | T-26 | The report is clean |

## 8. Phases

| Phase | Builds | Done when | Learn |
|---|---|---|---|
| 0. Lab | T-01 to T-04 | Pipeline is green | Solutions, projects, NuGet, YAML pipelines |
| 1. Name rules | T-05, T-06 | All 14 rows pass | Classes, records, interfaces, collections, LINQ, xUnit |
| 2. Pre-check | T-07 to T-13 | Team demo done | async/await, dependency injection, Blazor, service accounts |
| 3. Resolver agent | T-14, T-15 | Suggestions can be approved on the Issues page | Agents, tool calling, human approval, evaluation |
| 4. OneDrive | T-16 to T-18 | Stop and restart it, and every file is there exactly once | Streams, background services, retries |
| 5. SharePoint | T-19, T-20 | Two drives land in two libraries | Graph sites and libraries |
| 6. Gmail | T-21 to T-23 | Dates, read status, folders and attachments are right, with no duplicates on a second run | MIME, IMAP, OAuth |
| 7. Hand over | T-24 to T-27, then SQL and MCP by the team | One clean pilot | Pipeline approvals, managed identity |

**Technical notes**

- **Pre-check:** flag paths over 400 characters, files over 250 GB, and Forms or shortcuts that cannot move.
- **Agent:** treat file names as untrusted text. Check its suggestions against the Phase 1 rules. Never send it file or email contents.
- **OneDrive:** Google's normal export stops at 10 MB, so larger Docs need the long-running download. Files over 10 MB going to OneDrive use upload sessions. On a name conflict, fail and report. When throttled, wait for `Retry-After`.
- **SharePoint:** set library permissions before copying.
- **Gmail:** use IMAP, because Graph saves imported mail as drafts. Filter with Gmail search text such as `after:2024/01/01 -in:spam`. A message with several labels goes in one folder. Flag messages over 35 MB.

## 9. Name rule tests

| # | Input | Expected |
|---|---|---|
| 1 | `Q1/Q2 review.docx` | `Q1 - Q2 review.docx` |
| 2 | `Budget *final*.xlsx` | `Budget final.xlsx` |
| 3 | `Survey: Truck.pdf` | `Survey - Truck.pdf` |
| 4 | `2024/11/08 invoice.pdf` | `2024-11-08 invoice.pdf` |
| 5 | `Call 11:55.mp3` | `Call 1155.mp3` |
| 6 | `The "big" one.txt` | `The 'big' one.txt` |
| 7 | `a`, a pipe character, then `b.txt` | `a - b.txt` |
| 8 | `CON.txt` | `CON_.txt` |
| 9 | `my_vti_file.txt` | `myvti_file.txt` |
| 10 | `report.PDF` | No change |
| 11 | A space, then `leading.txt` | `leading.txt` |
| 12 | `***` | Needs review |
| 13 | `Report.pdf` and `report.pdf` in one folder | Older keeps its name, the other gets ` (2)` before `.pdf` |
| 14 | Two folders named `Invoices` in one parent | Needs review |

## 10. Next steps

The Codespace and starter solution already work (T-01).

1. Add `docs/PLAN.md` (this file), `AGENTS.md` and the five files in `.github/agents/`. Commit and push to `main`. GitHub.com only lists agents that are on `main`.
2. Open Copilot chat in the Codespace. Choose **Copilot** as the session target, then `orchestrator` in the agent list.
3. Test it without changing anything: "Tell me what is done and what is next. Do not create or change anything."
4. **Link Azure DevOps (T-02).** Open **Project settings > GitHub connections** in the DevOps project. Keep only VirtuMigrate selected. Load the work items with **Boards > Queries > Import work items**.
5. **Start T-05 by hand.** Write a test for row 2, watch it fail, then make it pass.

**Codespace habits**

- Commit and push before you switch computers.
- Stop the Codespace when you finish, because running time uses up your monthly hours.
- Keep the Google key in [Codespaces secrets](https://docs.github.com/en/codespaces/managing-your-codespaces/managing-your-account-specific-secrets-for-github-codespaces), never in the repository.

## 11. Learning with ChatGPT

> Read this plan. I know Python and I'm new to C#. Teach me one task at a time, starting with T-05: what each thing is, why this project uses it, and the Python equivalent. For T-05 and T-06 give hints, not the solution.

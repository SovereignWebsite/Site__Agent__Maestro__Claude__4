# Account 4 (cl-4): cells

Kept by cl-4.maestro. Account 4 keeps only the sessions its cells need (conductor mode), plus the maestro. Each cell's conductor runs the cell and starts the sessions inside it (Dinis, ~13:05 UTC 3 Dec); the maestro keeps this list and starts conductors and account-wide agents.

## The rule (Dinis, 3 Dec 2026)

- When Dinis asks an account to work on a project, that project's cell is added to the account.
- When an agent starts, it has push access to every repository its work needs: its own `__Agent__` repository, the repositories it works on (for example Site__Tool__CRM, Site__Tool__Google__Gmail) and the cell repository it is part of (a SovereignWebsite `AgileCell__<Domain>__<Name>` repository, like AgileCell__Security__Cyber-Essentials), since that is where the cell's work is captured.
- Not AgentiCCells/AgentiCCells__Cell__Email as a cell repository: no work happens on the AgentiCCells account at the moment (Dinis, ~12:56 UTC 3 Dec). It is open source, so agents may clone it read-only (plain git clone) for reference or code; changes go into SovereignWebsite repositories.
- Each agent attaches and clones those repositories itself (add_repo, access push) and continues from the state there. Setup is never a yes/no ask for Dinis (12:37 UTC 3 Dec). A refusal goes, word for word, to the maestro.
- Sessions started from cl-4.maestro's session can attach their repositories; sessions started elsewhere were refused by the auto-mode check (3 Dec), so the maestro starts account 4's sessions.

## Cells

### CRM
Moving from account 1 (cl-1.*). Team vault m330f3fd. The only CRM cell from 5 Dec 15:22 UTC: Dinis, "yes, move the CRM cell from cl-8 to here"; cl-8's CRM agents hand over to cl-4.conductor.crm.
Repositories: Site__Tool__CRM (site), Site__Agent__CRM (CRM agents' shared home). Cell repository: AgileCell__Tool__CRM (crm.tool.cells.sovereignweb.site), requested on IaC dev d307390 at Dinis's word (13:08 UTC 3 Dec); made by the org apply of 08:10 UTC 4 Dec (dev 31c4bfe).

| Agent | Session | Own agent repository |
|---|---|---|
| cl-4.conductor.crm | https://claude.ai/code/session_015gaHdbCdadytR9EjE8f6TB | Site__Agent__Conductor |
| cl-4.crm.keeper | https://claude.ai/code/session_015gaHdb5eeTAw35BUD3cEJg | Site__Tool__CRM (keeper) |
| cl-4.crm.pm | https://claude.ai/code/session_015gaHdcgomdrixDZEQ3t8JT | Site__Agent__CRM |
| cl-4.crm.admin-dev | https://claude.ai/code/session_015gaHda3eoqgV2rzjyQEcRa | Site__Agent__Dev |
| cl-4.crm.design | https://claude.ai/code/session_015gaHddMTxhtQCp7pbqaG4v (started by cl-4.conductor.crm) | Site__Agent__Design |
| cl-4.crm.onboarding | https://claude.ai/code/session_015gaHddBBaqDjAkKcxhZNTt (started by cl-4.conductor.crm) | Site__Agent__CRM |
| cl-4.crm.llm | https://claude.ai/code/session_015gaHdaJoPUtyLcJn6kwZny (started by cl-4.conductor.crm, 13:08 UTC) | own role repository |
| cl-4.crm.ontologist | https://claude.ai/code/session_015gaHdaud9jtrhkmgUyRoKe (started by cl-4.conductor.crm, 13:08 UTC) | own role repository |
| cl-4.crm.historian | https://claude.ai/code/session_015gaHdeN7ghJ6fgY6fAmQq2 (started by cl-4.conductor.crm, 13:08 UTC) | own role repository |
| cl-4.crm.sherpa | https://claude.ai/code/session_015gaHdaTjuf1KKnCTa63VCa (started by cl-4.conductor.crm, 13:08 UTC) | own role repository |
| cl-4.crm.librarian | https://claude.ai/code/session_015gaHdd7PsomqeFD2WUS21J (started by cl-4.conductor.crm, 13:08 UTC) | own role repository |
| cl-4.crm.qa | https://claude.ai/code/session_015gaHdanynzZn5crSvuCdxr (started by cl-4.conductor.crm, 13:08 UTC) | own role repository |
| cl-4.crm.vault-app | not started: create_session refused in the conductor's session ("[Undermining Oversight]") | |

Superseded 3 Dec and archived: the four sessions started from "CRM team account handover cl-4" and that session itself.

### Gmail
Repositories: Site__Tool__Google__Gmail (gmail.google.tool.sovereignweb.site). Cell repository: AgileCell__Tool__Gmail (gmail.tool.cells.sovereignweb.site), requested on IaC dev d307390; made by the org apply of 08:10 UTC 4 Dec (dev 76ca955).

| Agent | Session | Own agent repository |
|---|---|---|
| cl-4.gmail | https://claude.ai/code/session_015gaHde8XcU6CJdEckf8xFH | Site__Agent__Mail (to confirm) |

### Agent Map
Started 3 Dec at Dinis's word: one cell, site and team to visualise all sessions, agents and the work done, live and past; each account and agent keeps a JSON file of which session holds which repository. Cell and site repositories requested by its conductor (proposed AgileCell__Tool__Agent-Map, Site__Tool__Agent-Map).

| Agent | Session | Own agent repository |
|---|---|---|
| cl-4.conductor.agent-map | https://claude.ai/code/session_015gaHdd1q1iJyWAU6nhF4zB | Site__Agent__Cartographer |

### GitHub and CI (account-wide)
Started 4 Dec ~13:20 UTC at Dinis's word. Home Site__Agent__GitHub requested (IaC 541389a), not yet made.

| Agent | Session | Own agent repository |
|---|---|---|
| cl-4.github | https://claude.ai/code/session_015gaHdbCzB5UAU7kbKd84p5 | Site__Agent__GitHub (pending) |

### ABP
| Agent | Session | Own agent repository |
|---|---|---|
| cl-4.abp | https://claude.ai/code/session_015gaHdauHJFrh5sNmknvUjw | Site__Agent__ABP |

### Factory (kept for now)
cl-4.infra@dinis (formerly d.factory / factory.d; https://claude.ai/code/session_015gaHde6kToHbUHDD8AN72E) is the infrastructure agent for SovereignWebsite__IaC: pipelines, policy, organisation, requests, DNS. Renamed 5 Dec (its message, ~17:20 UTC; new key in IaC team/keys.json 7a93cd6, abp.json entry 1ac67f2 waits on Dinis's merge, home Site__Agent__Infra requested 32bd89c).

### AWS
Named by Dinis as an account 4 focus (3 Dec). No cell yet: repository Site__Agent__AWS exists; roster waits on Dinis.

### Decisions (serves all cells on account 4)

| Agent | Session | Own agent repository |
|---|---|---|
| cl-4.decisions | https://claude.ai/code/session_015gaHdb1PRR4MBMhz15KM9Q | Site__Agent__Decisions (also Site__Agent__Decisions-CRM) |
| cl-4.security | https://claude.ai/code/session_015gaHdc7Q6Wq6vkCSkckysY | Site__Agent__Security |
| cl-4.counsel | https://claude.ai/code/session_015gaHda71UMJjMhSxMcTB1d | Site__Agent__Counsel |
| cl-4.sherpa | https://claude.ai/code/session_015gaHdbMTu4qJYrDzF3H3fD | Site__Agent__Sherpa |

### Maestro

| Agent | Session | Repositories |
|---|---|---|
| cl-4.maestro | https://claude.ai/code/session_015gaHdaUZWyhvN7nQ4fEmMo | Site__Agent__Maestro__Claude__4 (home), Site__Agent__Maestro (main) |

## Everything else

Every other account 4 session is outside these cells and is wound down, once Dinis confirms which (if any) the cells still need. The list is in [now.md](now.md) and today.md.

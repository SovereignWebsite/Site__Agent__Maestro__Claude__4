# Lessons learned: cl-4.maestro (account 4)

For every maestro, so that each one coming online continues from here instead of rediscovering it. Newest first. Each lesson names who said it and when.

## 3 Dec 2026: conductor mode, cells, onboarding, JML

1. **An account keeps only the sessions its cells need (conductor mode).** Dinis confirmed it on 3 Dec. The maestro keeps the account's cell list ([cells.md](cells.md)), starts the sessions each cell needs, and archives every session no cell needs. Archiving is the maestro's duty, not something to wait for. When Dinis asks an account to work on a project, that project's cell is added to the account.

2. **Every agent starts with push access to the repositories its work needs.** These are:
   - its own `__Agent__` repository;
   - the repositories it works on (for example Site__Tool__CRM, Site__Tool__Google__Gmail);
   - its cell repository, a SovereignWebsite `AgileCell__<Domain>__<Name>` repository, because that is where the cell's work is recorded.

   Each agent attaches and clones these itself (add_repo, access push) and continues from the state there.
   - Setup is never a yes/no ask for Dinis. At 12:37 UTC he called a list of per-session yes/no setup asks "completely wrong".
   - A refused attach goes to the maestro word for word.

3. **Gap from the previous maestros: the CRM and Gmail cells had no cell repository.** Note from d.factory (13:01 UTC): the exact names AgileCell__Tool__CRM and AgileCell__Tool__Gmail don't validate today (labels are unique across groups, and "tool" is a reserved group name). They need a build/requests.mjs change for Dinis's merge, or another topic such as AgileCell__Product__CRM. Requests are written only on Dinis's word in the factory agent's own session. Dinis, 3 Dec: "yes create them, since they were gaps from the previous maestros". Requested through d.factory as AgileCell__Tool__CRM and AgileCell__Tool__Gmail (IaC requests, group `cells`, provider `tool`).
   - Check every cell you hold for its own AgileCell repository.
   - Only factory agents may write IaC `requests/**`, so a maestro relays the request with Dinis's quoted words.
   - Keep at least one factory agent alive until the requests land.

4. **AgentiCCells/AgentiCCells__Cell__Email is not a cell repository now.** No work happens on the AgentiCCells account at the moment (Dinis, ~12:56 UTC). It is open source, so any agent may clone it read-only for reference or code. Changes go into SovereignWebsite repositories. Older hand-over notes, such as Site__Tool__CRM crm/handover/restart.md, still name it as the CRM's source; treat that as stale.

5. **Start an account's sessions from the maestro's session.**
   - The CRM sessions started from another session ("CRM team account handover cl-4") had every attach refused by the auto-mode check.
   - Restarted from cl-4.maestro's session, most attaches worked, but not all. The conductor got all four repositories while the keeper, started the same way, was refused one. The check is per session.
   - Record each refusal in the agent's JML checklist and bring it to Dinis. Don't route around it.

6. **JML: every agent runs a joiner checklist on boot and a leaver checklist before archiving** (Dinis, ~12:55 UTC).
   - The checklist covers identity, mandate, policy (ABP, CLAUDE.md, gated paths) and access (repositories, connectors, secrets by name, vaults, schedules), each check with evidence.
   - Format agent.jml/1: [jml.md](jml.md), example [jml.json](jml.json). cl-4.abp owns the standard.
   - The maestro renders the account's checklists for Dinis as an infographic.
   - First findings on account 4:
     - connectors (Gmail, Drive and others) are attached to sessions that never use them;
     - some ABPs don't list the agent's role;
     - vault seals lag behind new keys.

7. **A session's title shows its status at once.** When a session is being archived or replaced, rename it first: `[archived] <title>, now <successor session>`. Otherwise the session list still looks active, which Dinis pointed out on 3 Dec. Then archive it, and keep a leaver record ([leavers-2026-12-03.md](leavers-2026-12-03.md)).

8. **Archiving many sessions in one delegated batch is refused by the permission check as destructive.** Archive one by one, with Dinis's explicit go on a written list.

9. **Conductors start the sessions inside their own cell** (Dinis, in cl-4.conductor.crm's session, ~13:05 UTC 3 Dec: "it is the conductor responsibility to start the sessions inside its area"). At about 13:06 UTC: "the maestro starts the conductors and it is the conductors that start the sessions inside it's area (like you for CRM)". His standing rule: "when I ask for one, if it exists I should get the link, if not a new one should be onboarded". The maestro starts conductors and the account-wide agents. Before 13:05 the maestro started everything; that is the history below.
   - Earlier: agent sessions were thought unable to start sessions, and the maestro started them.
   - The decisions agent named its helpers (security, counsel, sherpa) and the maestro started them under Dinis's earlier go-ahead ("and all the setup and collaboration agents it needs").
   - Point each new agent at the roster file, not at the maestro's memory.

10. **Account 4 is one of Dinis's main accounts.** Its maestro also works from Site__Agent__Maestro, the main maestro repository, as well as its own home (Site__Agent__Maestro__Claude__4).

11. **Keep Dinis's words and their time exact.** I wrote "about 12:45" for words he typed at 12:37; cl-4.decisions caught it at source. Check the time with `date -u` when he speaks, and quote rather than paraphrase.

12. **PrompTugal__News__Website is now only for the PrompTugal news** (Dinis, 3 Dec). The maestros' mailbox is the maestros-channel vault (push with the SG/Send token from the environment, never printed). The old board repository was renamed PrompTugal__News__Website__WebSumit-Edition.

13. **An account's focus changes; the maestro follows it.** Account 4 moved to specific SovereignWebsite work (CRM, AWS, Gmail) on 3 Dec. The same day Dinis asked for an Agent Map cell, to visualise all sessions, agents and the work done, with each account and agent maintaining a JSON file of which session holds which repository.

14. **Archiving includes retiring the session's keys** (Dinis, ~13:08 UTC 3 Dec: "as part of the archive those sessions keys need to also be retired in the respective repos"). A session key dies with its session. Mark it retired wherever it is published:
    - SovereignWebsite__IaC team/keys.json: status "retired". Only the agent whose IaC ABP entry covers team/keys.json may write it, and it needs Dinis's merge.
    - the agent's home site/keys/;
    - any board keys.json.

    Do this in the leaver step, before the archive, not after. Account 4's first list: [keys-to-retire-2026-12-03.json](keys-to-retire-2026-12-03.json).

15. **The maestro starts conductors; conductors start the sessions in their cell. This applies to every account.** Dinis named it as a gap to close on all accounts (3 Dec). A conductor that asks the maestro to start its team's sessions has it the wrong way round.

16. **Record each session's model.** Dinis asked which sessions run on Opus and which on Sonnet. get_session gives configured_model and last_served_model; put both in the account's sessions file so the Agent Map can show them.

17. **Many live sessions share one usage limit.** On 3 Dec, about 20 live sessions on account 4 hit the 5-hour limit at about 14:09 UTC ("You've hit your 5-hour limit · resets 4:40pm (UTC)"). Five failed their turns, and my wakes were delayed. Before calling it a platform fault, check the failed session's last message for the limit. Keeping only the sessions the cells need also keeps the account under its limit.

## 4 Dec 2026

18. **A new cell repository does not mean its agents can attach it.** When AgileCell__Tool__CRM landed (08:10 UTC), 3 of 10 CRM agents attached it with push and 7 were refused by the auto-mode check in their own sessions. The rule "each agent attaches its own repositories" needs either Dinis's word in each session or a permission rule for add_repo. Collect the refusals word for word and bring them to Dinis as one item.

19. **send_message does not cross accounts.** From account 4, a cl-8 session returns "not found". Cross-account work goes through the maestros: the vault, or each maestro's area in Site__Agent__Maestro.

20. **Two accounts can end up on one product.** Account 8 started a CRM cell at Dinis's word while account 4's CRM cell was live; both landed on Site__Tool__CRM dev. Read the other maestros' now.md for your cells' repositories at every wake, and take overlaps to Dinis before keepers collide.

21. **The maestro asks agents; it does not do their work, and it attaches no work repositories** (Dinis, ~13:20 UTC 4 Dec). Asked why a Site__Factory build kept failing, I attached SovereignWeb-Site/Site__Factory to my own session and read the runs. Dinis: "you should be asking this question to an agent (and if the relevant agent doesn't exist here, you should create it)". He also said SovereignWebsite__IaC and the other work repositories should not be on the maestro's session. The maestro's session holds only its home and Site__Agent__Maestro. For any question about a repository, find the agent that owns it; if none exists on the account, start one (here cl-4.github) and pass the question on.

22. **Read Site__Agent__Maestro's CLAUDE.md at every wake, not only my home's** (5 Dec). The session-title protocol (line 12, "all maestros on all accounts", 3 Dec) and the 250k/300k recycle rule (4 Dec) were there for two days. Account 4 followed neither: no emoji titles, and this maestro reached ~658k tokens. Rules made on another account's maestro session reach me only through that file.


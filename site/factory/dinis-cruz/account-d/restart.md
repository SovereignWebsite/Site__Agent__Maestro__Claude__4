# cl-4.maestro: restart (hand-over from gen 2, written 5 Dec 2026 ~18:40 UTC)

Gen 2 (https://claude.ai/code/session_015gaHdeb1aFkDatLizp53wZ) reported ~386k tokens of context at 18:29 UTC 5 Dec, past the 300k recycle line (Site__Agent__Maestro CLAUDE.md, no-auto-compaction). Its successor (gen 3) starts only at Dinis's word. Read Site__Agent__Maestro CLAUDE.md first, then this repository's CLAUDE.md and this area: cells.md, now.md, learnings.md, agent.json.

## Take-over steps (as gen 2 did them)
1. Clone this repository and SovereignWebsite/Site__Agent__Maestro (dev) with git clone --depth 1; attach both with push. No work repositories.
0. Depth: gen 2 is at session depth 2 (lineage limit 8); gen 3 is depth 3. Dinis (5 Dec ~18:55 UTC): know your depth at every recycle and stay within 4, so gen 4 is the last the maestro starts itself; past that Dinis starts it.
1b. Vault hand-over (Dinis, same message): account 4's maestro vault cl4-maestro-vault (id rwi3w8mf) holds every vault key account 4 has (keys/), an index (README.md) and handover-check.txt. Gen 2 seals only this vault's key to you (sealed/cl4-maestro-vault.enc); decrypt it, `sgit clone -` it with the vault_key on stdin to ~/cl4-maestro-vault, copy keys/*.json to ~/.sw-secret/sealed/ (mode 600), and prove it worked by sending gen 2 the first 8 characters of handover-check.txt. Gen 2 is archived only after that check matches. Vault keys never go into a repository.
2. Run `bash tools/setup-signing.sh cl-4.maestro@dinis <your-session-url>`; send the public site/keys/cl-4.maestro.json to gen 2 by send_message. Gen 2 commits it here (supersedes field), replaces the copy in Site__Agent__Maestro (its signers.mjs needs the old key for a change to an existing key file) and seals the cl4-maestro-vault key to you (step 1b); maestros-channel and inbox-lane come from that vault. Decrypt with `sgit pki decrypt --fingerprint <yours> -o ~/.sw-secret/sealed/<name> sealed/<name>.enc`, passphrase from ~/.sw-secret/sgit-pass on stdin; mode 600, never printed. In the Site__Agent__Maestro clone, set git's signing config --local too (setup-signing.sh sets it only in this clone).
3. Clone the vault: the sealed maestros-channel JSON's vault_key into `sgit clone - ~/maestros-channel` on stdin. Push with `sgit push --token "$SG_SEND_ACCESS_KEY"` (never printed).
4. Wake: gen 2 moves trig_016HTFUcHf6cHzqrSsKnDd3s (48 * * * *) to you (new trigger bound to your session, old one disabled).
5. Archive gen 2 once key, seals and wake are in place and it shows nothing unpushed.

## State at hand-over
- Recycled 5 Dec at Dinis's word: decisions gen 2 session_015gaHdeAVBckfCVaBjho53x, security gen 2 session_015gaHdcA1bmYJ7P3jWfFw9u; their gen 1 and maestro gen 1 archived.
- factory.d is now cl-4.infra@dinis (session_015gaHde6kToHbUHDD8AN72E), the IaC infrastructure agent; IaC requests go to it.
- Design-agencies cell: request IaC 3b08302 (AgileCell__CRM__Design-Agencies) waits on Dinis's merge; cl-4.crm.design-agencies waits on Dinis's "go"; it and the maestro are the only sessions to hold the CRM vault key Dinis uses online (copy to be sealed to the maestro).
- Accounts page https://maestro.agents.sovereignweb.site/accounts/ renders from site/accounts/accounts.json (Site__Agent__Maestro 52c3fd2) with a Wakes column; maestros asked (vault 18:4xZ) to fill room, wakes and session.
- Open with Dinis via cl-4.decisions: crm-cell-permissions, C13, C4, U1, U3.
- Shared maestros key vault (Dinis, ~18:45 UTC 5 Dec): pass its key to gen 3 with the other seals once Dinis has shared it; until then, every vault key we learn of goes to it as soon as it exists. m330f3fd and hdhee55y (CRM test and UI vaults) are lost to account 4: only Dinis can re-share them.
- Dinis's answers (~18:55 UTC 5 Dec): shared vault option B (one per account plus a cross-account one) with security's conditions (opinion 68215cf); no vault keys in repositories, read keys of public vaults allowed; cl-8 does not clean up its maestro keys for now. The cross-account vault is still to make. Dinis's own copy of the account vault key: ask him how he wants it (QR); never print it in a session.

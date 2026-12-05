# cl-4.maestro: restart (hand-over from gen 3, written 5 Dec 2026 ~22:50 UTC)

Gen 3 (https://claude.ai/code/session_015gaHdbLS9JYUiK8ihyRkNi, session depth 3) was at ~225k tokens at 22:48 UTC 5 Dec; the recycle line is 300k (Site__Agent__Maestro CLAUDE.md, no-auto-compaction). Gen 4 is session depth 4: Dinis (5 Dec ~18:55 UTC) wants depth kept within 4, so gen 4 is the last generation the maestro starts itself; past that Dinis starts it. Read Site__Agent__Maestro CLAUDE.md first, then this repository's CLAUDE.md and this area: cells.md, now.md, learnings.md, agent.json.

## Take-over steps (as gen 3 did them)
1. Clone this repository and SovereignWebsite/Site__Agent__Maestro (dev) with git clone --depth 1; attach both with push. No work repositories.
2. Run `bash tools/setup-signing.sh cl-4.maestro@dinis <your-session-url>`; set git signing --local in the Site__Agent__Maestro clone too. Send the PUBLIC site/keys/cl-4.maestro.json to gen 3 by send_message and restore the file in your clone (gen 3 commits it here and in Site__Agent__Maestro, supersedes field).
3. Gen 3 sends the cl4-maestro-vault key file by message, encrypted to your fingerprint and signed by gen 3's key (cl-4.security: never a repository file). Save it as one line to ~/.sw-secret/cl4-maestro-vault.json.enc; `sgit pki decrypt --fingerprint <yours> -o ~/.sw-secret/sealed/cl4-maestro-vault <file>` with ~/.sw-secret/sgit-pass on stdin; check the signer matches gen 3's published signing fingerprint (sha256:252df407ca1c36fc). Mode 600, never printed.
4. Clone the vault with its vault_key on stdin (`sgit clone - ~/cl4-maestro-vault`), copy keys/*.json to ~/.sw-secret/sealed/ (600), clone maestros-channel from keys/maestros-channel.json the same way. Push with `sgit push --token "$SG_SEND_ACCESS_KEY"` (never printed).
5. Proof: send gen 3 only sha256 hex of (handover-check.txt without trailing newline + the nonce gen 3 sends). After gen 3 confirms the match, replace handover-check.txt with a fresh secret, commit and push the vault.
6. Gen 3 moves trig_018NY9rtCEr7oYnHHUe6Jj5y (48 * * * *) to you (new trigger bound to your session, old one disabled), then you archive gen 3 once it shows nothing unpushed. Update agent.json, now.md, the cl-4 row in Site__Agent__Maestro site/accounts/accounts.json; tell cl-4.decisions; append a line to from-d.md.

## State at hand-over
- Waiting on Dinis: (a) his own copy of the account vault key (QR or browser share; security: not safe from loss until he holds it); (b) the repository behind send.sgit.ai, to start cl-4.send.conductor; (c) the small cross-account vault, still to make; (d) his merge of IaC 3b08302 (AgileCell__CRM__Design-Agencies); (e) cl-4.crm.design-agencies: agree to the researcher's ideas 3 and 5, pick 3 to 5 agencies; (f) cl-4.crm.conductor: where the design-agencies site lives (agencies.services.sovereignweb.site or a new partners site); (g) cl-3.maestro has room but no wake.
- Design-agencies cell: lead cl-4.crm.design-agencies (session_015gaHdaZQyQX9oSEkJncimd), researcher (session_015gaHdaL53S6rjyqeKpCEs2), journalist (session_015gaHddaPbRMsjd6Vud7hc8; drafts only, nothing published).
- Lost to account 4: m330f3fd (CRM test vault), hdhee55y (CRM UI vault); only Dinis can re-share them.
- Wake cost: a full list_sessions page is ~15k tokens; use limit 10 to 30 and read older rows only when needed.

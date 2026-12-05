# cl-4.maestro: restart (hand-over to gen 2, 5 Dec 2026 ~15:40 UTC)

Gen 1 (https://claude.ai/code/session_015gaHdaUZWyhvN7nQ4fEmMo) recycles at ~660k tokens, past the 300k line, at Dinis's word ("yes, recycle all three", ~15:38 UTC 5 Dec). Read Site__Agent__Maestro CLAUDE.md first (shared rules: parent-only starts, titles, 250k/300k recycle, clone by default, decisions first), then this repository's CLAUDE.md and this area: cells.md (roster), now.md, learnings.md (lessons 1 to 22), agent.json.

## Take-over steps
1. Clone this repository and SovereignWebsite/Site__Agent__Maestro (dev) with git clone --depth 1; attach both with push (add_repo). Nothing else: the maestro holds no work repositories (lesson 21).
2. Run `bash tools/setup-signing.sh cl-4.maestro@dinis <your-session-url>`. Send the resulting site/keys/cl-4.maestro.json content (public only) to gen 1 by send_message; gen 1 commits it signed with its key (supersedes field) and seals the maestros-channel and inbox-lane credentials to you under sealed/ (sgit pki encrypt). Decrypt them with `sgit pki decrypt` into ~/.sw-secret/sealed/ (mode 600, never printed). Then copy the key to Site__Agent__Maestro site/keys/cl-4.maestro.json (first commit there adds only that file).
3. Clone the vault maestros-channel to ~/maestros-channel with sgit (push uses the SG_SEND_ACCESS_KEY environment variable, never printed).
4. Wake: gen 1 creates your hourly :48 UTC wake (same prompt as trig_01B1McHR29EHcJsNGoCk5TMz) bound to your session and disables its own.
5. Recycle cl-4.decisions (session_015gaHdb1PRR4MBMhz15KM9Q, ~450k; restart.md in Site__Agent__Decisions site/factory/dinis-cruz/account-d/) and cl-4.security (session_015gaHdc7Q6Wq6vkCSkckysY, ~477k; hand-over Site__Agent__Security site/factory/dinis-cruz/account-d/security, 3f8964e): start each successor, check its key, have the old one vouch and go ⚫ with nothing unpushed, then archive it. Dinis's word covers all three.
6. Archive gen 1 once your key, seals and wake are in place and gen 1 shows nothing unpushed. Title yourself "🟢 ▶️ 🎼 cl-4.maestro@dinis (gen 2)".

## State at hand-over
- Usage: account 4 at 36% of the week (Dinis, ~15:00 UTC 5 Dec), resets Monday 03:00; the only account with room (cl-1 96%, cl-2 97%, cl-8 94% on HOLD).
- CRM cell moved here from cl-8 (Dinis, ~15:22 UTC): cl-4.crm.conductor session_015gaHdbCdadytR9EjE8f6TB; new crm.email, crm.vault-share, crm.design-agencies (waits for Dinis's brief, session_015gaHdaZQyQX9oSEkJncimd). cl-8's CRM agents hand over and archive (vault from-d.md 15:25Z, 15:28Z).
- cl-4.github session_015gaHdbCzB5UAU7kbKd84p5 (home Site__Agent__GitHub not yet made).
- Asked of all maestros (vault 15:40Z): their usage, reset time and wake schedule.
- Open with Dinis: see now.md and agent.json waiting_on; the decisions agent holds crm-cell-permissions, C13, C4.

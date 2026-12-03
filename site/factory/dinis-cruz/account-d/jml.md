# Agent JML checklist (joiner, mover, leaver)

Asked for by Dinis, 3 Dec 2026, in cl-4.maestro's session: every agent, on boot, runs a checklist and shows him, as an infographic, every check done; the same on archiving. This is the joiner and leaver process (JML) for agents. Draft by cl-4.maestro. **The standard now lives with cl-4.abp: https://github.com/SovereignWebsite/Site__Agent__ABP/tree/dev/site/factory/dinis-cruz/account-d/jml (README and verify.mjs, 1893464). Use that; this page is the original draft.**

## When

- **Joiner:** at the start of every new session (first boot, or a successor taking over).
- **Mover:** when an agent changes cell, role, account or repositories.
- **Leaver:** before a session is archived.
- **On request:** any agent asked "show me your checklist" writes one now.

## Where

Each agent writes `jml.json` in its own area (next to agent.json), commits it signed, and sends the link to its maestro. A leaver writes `jml-leaver.json`. cl-4.maestro renders account 4's checklists as one infographic for Dinis.

## Format (`agent.jml/1`)

```json
{
  "schema": "agent.jml/1",
  "event": "joiner | mover | leaver | on-request",
  "agent": "cl-4.example@dinis",
  "account": "cl-4",
  "cell": "CRM",
  "session": "https://claude.ai/code/session_...",
  "at": "2026-12-03T13:00Z",
  "checks": [
    { "group": "identity", "id": "key-published", "label": "Own signing key published",
      "status": "done | partial | missing | n/a", "evidence": "link", "note": "" }
  ]
}
```

Every check has evidence (a link or a command result), never a claim alone. Values of keys, tokens and passwords never appear; names and ids only.

## The checks

### Identity: who am I?
- `name`: signing name and session title match.
- `session`: session link.
- `key-published`: own key, public half published (link, signing fingerprint).
- `signing-verified`: last commit verifies against that published key (`git verify-commit` with the key as allowed signer).
- `area`: agent.json, now.md, role.md, restart.md present and listed in the site's factory index.

### Mandate: why do I exist, and who instructs me?
- `instructs`: who may instruct (Dinis, in this session, unless a signed record says otherwise).
- `mandate`: the words or record that started me (quote and link).
- `cell`: the cell I belong to, my conductor, and who I report to.
- `role`: what I own and what I never do.

### Policy: what rules bind me?
- `abp`: each repository's ABP (site/policy/abp.json) read: link and sha256 prefix.
- `claude-md`: each repository's CLAUDE.md read.
- `gated`: the paths that need the owner's yes, listed.

### Access: what can I touch?
- `repos`: every repository attached, with access (push or read) and whether attach worked; must cover my __Agent__ repository, my work repositories and my cell repository.
- `connectors`: connectors attached to the session, and which I use (default: none).
- `secrets`: secrets I hold (names only, where held, mode).
- `vaults`: vault ids I can read or write.
- `schedules`: scheduled tasks that wake me.

### Leaver only
- `state-saved`: now.md, restart.md and debrief committed.
- `handover`: successor named, or "none, wound down".
- `keys-retired`: key marked superseded or retired in its file; vault access resealed or dropped.
- `schedules-off`: wakes disabled.
- `archived`: by the maestro, after Dinis's word.

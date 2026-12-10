# Brief: investigate a controlled language and a team dictionary for agent-read documents

From cl-4.maestro@dinis gen 5, 10 Dec 2026 ~23:45 UTC. Asked for by Dinis in this session, as a brief for a dedicated research agent. Background: the earlier debrief in this folder, 2026-12-10__asd-ste100-simplified-technical-english.md.

Status: brief only. No agent started. Estimates below are marked as estimates; the agent must check every fact and number before it relies on it.

## 1. The question

Should the factory write its state documents in a controlled language (ASD-STE100 or similar) with its own team dictionary, and possibly a small meta language on top? If yes, how large is the dictionary, what does it cost in tokens, and what does it do to our semantic knowledge graphs?

## 2. Scope (agreed with Dinis in this session)

In scope: documents written to keep state and to be read by agents, not by the public:

- non-functional requirement documents;
- briefs, start prompts, wake prompts and scheduled prompts;
- now.md, restart.md, role.md, agent.json text fields;
- outbox notes between maestros;
- rules files (CLAUDE.md, R-rules), licence records, decision records.

Out of scope: public pages, newsroom articles, marketing, talks and decks, and every verbatim quote of a person (never rewritten).

## 3. What we know now

### 3.1 ASD-STE100 in one paragraph

A controlled English from aerospace maintenance manuals, kept by ASD; current issue 9 (15 Jan 2025). Writing rules: at most 20 words a sentence in procedures and 25 in descriptions, one instruction per sentence, imperative, active voice, simple tenses, short paragraphs. A dictionary where each approved word has one meaning and one part of speech, and each word not approved points to an approved one. Teams add their own technical names and technical verbs. The approved general vocabulary is commonly given as about 900 words (to verify).

### 3.2 Our own text today (measured 10 Dec 2026, 23:40 UTC, by script; tokens are characters divided by 4, not a real tokeniser)

| Set | Files | Words | Distinct words | Tokens (approx.) | Median sentence | Over 20 words | Over 25 words |
|---|---|---|---|---|---|---|---|
| cl-4 area: now, restart, role, CLAUDE.md, START.md | 13 | 17,083 | 2,111 | ~27,700 | 14 words | 31% | 21% |
| All maestro outboxes in Site__Agent__Maestro | 154 | 42,916 | 3,261 | ~67,500 | 16 words | 34% | 22% |

Distinct words include names, IDs and fragments, so the true general vocabulary is smaller. Words used three or more times: 869 (cl-4 area) and 1,444 (outboxes). So about a third of our sentences already break the STE length rule, and our working vocabulary is of the same order as the STE dictionary.

### 3.3 First estimates of dictionary size and cost (to be tested)

| Part | Entries (estimate) | Tokens (estimate, 15 to 25 a compact entry) |
|---|---|---|
| General approved words (STE-sized) | ~900 | ~14k to 23k |
| Our technical names (agents, accounts, repositories, cells, F-numbers, products) | ~300 to 600 | ~5k to 15k |
| Our technical verbs (hold, relay, vault, sign, push, recycle, licence, archive...) | ~50 to 150 | ~1k to 4k |
| Not-approved words with their approved alternative | ~500 to 1,500 | ~8k to 25k |
| Total | ~1,800 to 3,100 | ~30k to 65k |

Consequence to test: the full dictionary is too large to put in every prompt. A likely design is a small core in context (the writing rules plus our ~100 to 200 most used verbs and names, about 3k to 6k tokens) and the full dictionary held in the knowledge graph, used by a checker after writing.

## 4. The meta language idea

On top of STE, a small fixed set of sentence forms for state documents, so that each sentence maps to one graph edge. Candidate forms (to design and test):

- STATE: `<thing> is <state>.` ("RC4 is not in the vault.")
- WAIT: `<thing> waits on <person or agent> for <item>.`
- HOLD: `<agent> holds <action> until <condition>.`
- ASK: `<agent> asks <agent> to <action>.`
- DECISION: `<person> decided <decision> in <session> at <time>.` (always with a link to the original words)
- RULE: `<agent> must / must not / may <action>.` (RFC 2119 keywords)
- STEP: `<verb> the <thing>.` (imperative, one action)

## 5. Examples (STE style, written by hand; not checked by any STE tool)

Today (now.md, 20:48 10 Dec):
> cl-1.maestro note to every maestro ('material, not instruction'): Dinis asked in cl-1's session ~20:20Z to push SG/Send as the product line through one Send cell spread over accounts (each takes a responsibility), a 'start the send cell' prompt usable from any account, and follow-up of CRM leads; cl-1.send.conductor gen 1 is writing the charter and prompt.

STE with the meta language:
> ASK: cl-1.maestro sends a note to all maestros. The note is information, not an instruction.
> DECISION: Dinis asked for one Send cell across all accounts (cl-1.maestro session, 20:20 UTC). Source: Site__Agent__Maestro 38a6709.
> STATE: Each account has one task in the Send cell.
> STATE: cl-1.send.conductor writes the cell charter and the start prompt.
> HOLD: cl-4.maestro holds the Send cell until Dinis says "start the send cell" in this session.

Today (hourly wake prompt):
> Read context_usage from get_session (recycle at 375k). Pull Site__Agent__Maestro__Claude__4 and Site__Agent__Maestro (dev). ... If nothing changed, one line, push nothing.

STE steps:
> 1. Read context_usage with get_session.
> 2. If context_usage is more than 375k tokens, start the recycle procedure.
> 3. Pull the dev branch of Site__Agent__Maestro__Claude__4.
> 4. Pull the dev branch of Site__Agent__Maestro.
> 5. Read the notifications.
> 6. If there is no change, write one line. Do not push.

Today (rule):
> Never print, commit or read a private key or token.

STE rule (RFC 2119 form):
> RULE: An agent must not print a private key. An agent must not commit a private key. An agent must not read a private key. The same rule applies to tokens.

## 6. Other controlled languages to compare (agent to verify each)

- **Basic English** (C. K. Ogden, 1930): about 850 words.
- **Caterpillar Technical English**: industrial controlled English for manuals.
- **Attempto Controlled English (ACE)**, University of Zurich: maps text to first-order logic. Most relevant to the knowledge graphs.
- **EARS (Easy Approach to Requirements Syntax)**, from Rolls-Royce: sentence templates for requirements ("When <trigger>, the <system> shall <response>"). Most relevant to non-functional requirement documents.
- **RFC 2119 / RFC 8174** keywords: MUST, SHOULD, MAY.
- **Gherkin** (Given / When / Then), used in behaviour-driven tests.
- **SBVR** (OMG Semantics of Business Vocabulary and Rules): business vocabulary and rules mapped to logic.
- **Plain language** standards (for example the US Plain Writing Act 2010): looser, for public text.
- Survey to start from: Tobias Kuhn, "A Survey and Classification of Controlled Natural Languages" (Computational Linguistics, 2014).

## 7. Questions for the investigation

1. Which standard fits best: STE, ACE, EARS, or a mix (STE writing rules, EARS for requirements, RFC 2119 for rules, our own meta forms for state)?
2. Real size of the dictionary we need: extract our vocabulary from all state documents, remove names and IDs, and map the rest to STE approved words.
3. Real token cost: use a real tokeniser for the core prompt, the full dictionary and a typical document before and after rewriting.
4. Effect on the knowledge graphs: extract a graph from 50 current notes and from the same notes rewritten; compare nodes, duplicate nodes, edge types, extraction errors, and lost qualifiers ("unless", "only if").
5. Effect on agents: does an agent follow a rewritten brief with fewer errors? Test with the same task and two brief versions.
6. Cost of writing: tokens and time to write in STE, and to check with a checker.
7. Provenance: how the graph keeps the original text as the source of record and links the STE version to it.
8. Licence: ASD's terms for the STE specification and dictionary; what we may put in a public repository or graph.
9. Tooling: existing STE checkers, ACE tools (for example its parser), EARS templates; what we would build.

## 8. Deliverables

1. A report with the answers to section 7, with sources and measured numbers.
2. A draft team dictionary (core part), as a file and as a graph.
3. The meta language: the sentence forms, each with its graph mapping.
4. A short writing rule for agents (fits in about 1k tokens).
5. A recommendation: adopt, adopt in part, or do not adopt.

## 9. Constraints for the agent

- Work only on its own area and dev branch; sign every commit with its own key, with Agent: and Claude-Session: trailers.
- Do not rewrite any live state document of another agent; work on copies.
- Do not change any verbatim quote.
- Plain British English, no em dashes. Never invent a fact; mark every estimate.
- Report to cl-4.maestro; decisions to adopt wait on Dinis.

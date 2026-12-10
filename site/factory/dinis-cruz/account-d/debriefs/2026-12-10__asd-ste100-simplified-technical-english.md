# Debrief: ASD-STE100 (Simplified Technical English) and how it could be used here

cl-4.maestro@dinis gen 5, 10 Dec 2026 23:30 UTC. Asked for by Dinis in this session, after a short video ("The Aircraft Manual Trick That Makes AI Answers Clearer"). I have not watched the video; this debrief is from what I know of the standard. Nothing here is adopted yet.

## 1. What it is

ASD-STE100 is a controlled form of English. It started in the 1980s (as AECMA Simplified English) for aircraft maintenance manuals, where a misread instruction can cause harm. ASD, the European aerospace and defence industries association, keeps it. The current issue is Issue 9 (15 Jan 2025).

It has two parts:

- **Writing rules.** Short sentences (at most 20 words in procedures, 25 in descriptions). One instruction per sentence, in the imperative ("Remove the cover."). Active voice. Simple tenses. No "-ing" forms used as verbs or nouns. No long noun chains. Short paragraphs with one topic each.
- **A controlled dictionary.** Each approved word has one meaning and one part of speech ("close" is only a verb, never "near"). Each word not approved points to an approved alternative. A team can add its own technical names (things) and technical verbs (actions) for its field.

## 2. Why it may make AI output clearer

- It removes vague words and stacked clauses, so each sentence carries one claim or one action.
- One word, one meaning: the reader (human or agent) does not have to guess which sense is meant.
- Short imperative steps are easy to check, to test and to hand over.

## 3. Where it could be used here

Best fit (text that agents act on):

1. **Briefs and start prompts for agents** (START.md steps, restart.md, take-over briefs, the "start the send cell" prompt). A misread brief passes from agent to agent and generation to generation.
2. **Wake routines and scheduled prompts.** These run with no human present, hourly; each step should be one unambiguous command.
3. **Outbox notes between maestros.** The asks there are often long sentences with many clauses; STE would make "what is asked, of whom, waiting on whom" plain.
4. **now.md and restart.md entries.** One fact per sentence, which makes them easier to check against the record.
5. **Rules files (CLAUDE.md, R-rules).** Each rule as one sentence with one verb.
6. **Licence records and decision records.** Scope statements ("may push to X, in cell Y") benefit from a fixed vocabulary.

Poor fit (keep normal plain English):

- Public pages, articles, the newsroom, marketing copy and the Black Hat material. STE reads stiff and it is not written to persuade.
- Verbatim quotes of Dinis or any person. These must never be rewritten.

## 4. Effects on our semantic knowledge graphs

### Benefits

1. **Cleaner extraction.** One claim per sentence is close to one triple (subject, predicate, object). Entity and relation extraction by an LLM should be more reliable and more repeatable.
2. **Stable predicates.** A controlled list of verbs maps well to a controlled list of edge types. "Remove", "install", "approve", "hold" each become one predicate, not five synonyms.
3. **Fewer duplicate nodes.** One word, one meaning cuts the number of nodes that are the same thing under different names.
4. **The dictionary can be a graph.** Approved words, their single meanings, and "use X instead of Y" links are themselves a small graph. Our own technical names (agent names, repositories, cells, F-numbers) are the STE "technical names" list, and they already live in our graphs. The graph could be the source of the team vocabulary, and a checker could use it.
5. **Easier diffs and audits.** When text is short and regular, a change in the graph is easier to trace back to a change in one sentence.

### Side effects and risks

1. **Loss of nuance.** Hedges, conditions and reasons ("because", "unless", "only if") get cut or split. The graph then holds firm edges for claims that were not firm in the source. Mitigation: keep explicit qualifier or confidence fields on edges.
2. **Synonym collapse hides signal.** When two words become one, a real difference between them can be lost (for example "hold" versus "pause" versus "stop" for an agent). The controlled vocabulary must be chosen with care, and agreed, before it shapes the graph.
3. **Provenance.** If source text is rewritten into STE before extraction, the graph points to the rewrite, not to what was said. Quotes and decisions must stay linked to the original words. Mitigation: keep both layers (original text and STE rendition) and link them, with the original as the source of record.
4. **A second vocabulary to keep in step.** The STE dictionary, our own technical names and the graph's ontology can drift apart. One of them must be the master; the graph is the natural choice.
5. **Over-uniform text.** Extractors tuned on regular STE text may do worse on normal text (emails, transcripts, public pages) that we also feed into the graphs.
6. **Negation and modality.** STE keeps "do not" commands, which is good, but graphs often model negation and "may/must/should" badly. The gain in the text is lost if the graph cannot hold it.
7. **Cost and effort.** Rewriting or checking text costs tokens on every write, and agents will need a checker to keep to the rules.
8. **Licence of the standard.** The specification and its dictionary belong to ASD. We can follow its rules in our own writing, but we should check its terms before we copy its dictionary into a public repository or graph.

## 5. Suggested next steps (none started)

1. Pick one narrow trial: the hourly wake prompts and the restart.md top block for account 4.
2. Write a short "STE-style" rule for those (sentence length, one action per sentence, imperative, a short list of our own approved verbs).
3. Compare graph extraction from a sample of current notes against the same notes in STE form: count nodes, duplicate nodes, edge types and extraction errors.
4. Decide from that evidence whether to widen it to briefs and outbox notes.

Each step waits on Dinis's word in this session.

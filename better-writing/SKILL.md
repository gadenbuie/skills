---
name: better-writing
description: Improve prose for human readers using psycholinguistic evidence about prediction, working memory, information density, and sentence architecture. Use for reader comprehension, meaningful revision, and purposeful style when drafting, rewriting, editing, or reviewing documentation, essays, articles, blog posts, release notes, emails, chat replies, or agent output; especially when LLM prose feels bloated, over-compressed, bland, generic, or full of verbal tics. Also use for requests to make writing clearer, more interesting, more natural, or more pleasant to read. This is for prose quality, not detector evasion or code cleanup. Defaults to conservative revision of existing text while preserving meaning and voice.
---

# Better writing

Make prose easier to process and, where the genre calls for it, more interesting to read. Repair two opposing LLM failure profiles, then restore meaningful variation and semantic depth. Do not reduce the task to deleting tics, shortening sentences, or imitating corpus averages.

Read [references/psycholinguistics.md](references/psycholinguistics.md) before a substantive draft or revision. Use [references/examples.md](references/examples.md) to calibrate difficult edits. Consult [references/evidence.md](references/evidence.md) before citing research or when unsure how strongly a finding supports a technique.

## Choose the task and editing depth

- **Revise** existing prose by default. Preserve its substance and the author's voice.
- **Draft** from an idea, notes, or an outline. Establish the reader and hierarchy of ideas before composing.
- **Audit** without editing when asked. Locate each problem, explain its reader cost, and suggest a repair.

Use the requested depth when given. Otherwise use **standard revision**: make the smallest effective diff, retain headings and paragraph order, and rebuild only passages with confirmed structural problems. Use **deep revision** when the user requests it or local edits cannot fix the document's organization; state that larger reorganization is needed. Do not churn clean passages.

Infer audience, genre, and register from context. Ask only when an unanswered question would materially change the result. An explicit user-requested output format overrides the defaults in this skill.

## The working model

LLM prose can fail in two opposite directions. Many texts contain both profiles.

| Profile | Typical features | Reader cost |
| --- | --- | --- |
| **Bloated and informational** | empty participial tails, nominalizations, phrasal coordination, genre-inflated evaluation, stock importance claims and contrasts, recaps, excessive length | Attention goes to packaging rather than ideas; relations and emphasis remain vague |
| **Over-compressed** | coined collocations, long dependencies, reduced object relatives, noun stacks, novel denominal verbs, obscure personification, telegraphic fragments, private session jargon | The reader must supply missing cues, resolve ambiguous structure, and hold distant dependencies in memory |

**Flatness is a cross-profile symptom, not a third profile.** Evenly paced sentences, repeated templates, generic abstraction, and isolated assertions can survive either kind of cleanup. Use them to guide the positive restoration pass. Do not apply that pass to lists, tables, reference entries, or other deliberately parallel formats.

The positive target is not average sentence length or lexical density. It is writing whose form reflects its ideas: predictable where the reader needs orientation, varied where relationships differ, and precise where a distinction earns attention.

## Non-negotiable guardrails

1. **Preserve substance.** Before revising, make a private meaning ledger: main takeaway, claims and evaluations, facts, quantities, names, citations, code, conditions, negations, scope, uncertainty, attributions, terminology, and deliberate voice features. Preserve these unless the user asked to change the substance.
2. **Add no manufactured content.** Do not invent examples, anecdotes, opinions, evidence, causal relations, images, or personality. During revision, recover only claims and relations stated or unambiguously entailed by the source. If expressive text has no substantive idea, or reference text lacks necessary facts, say so; style cannot supply substance.
3. **Do not silently resolve ambiguity.** If a noun stack, metaphor, referent, or framing phrase supports multiple meanings, choose a neutral repair that preserves the ambiguity or flag it and ask when the distinction matters. Nominalized framing and evaluations may themselves be claims; do not delete them as empty without checking.
4. **Use genre and request fit, not human frequency, as the baseline.** Signposting, enumeration, recaps, questions, nominalizations, and dropped *that* all have legitimate uses. An unsupported evaluation is still the author's claim, not automatic permission to delete it.
5. **Treat features as hypotheses.** A construction is not a defect until its context establishes a reader cost. Protect quotations, established technical terms, conventional technical agency, deliberate figurative language, and genre-natural voice.
6. **Do not optimize detectors or numerical style metrics.** Do not target surprisal, sentence-length distributions, lexical diversity, or fixed sentence-type ratios.
7. **Do not run repeated tells-only passes after the confirmed problems are resolved.** Suppression eventually substitutes new tics and erodes precision. Validation fixes and a necessary structural repair are part of the integrated revision, not a new de-ticking campaign.

## Protect existing documentation

For repository documentation, start with an internal audit and edit only passages with demonstrated reader cost; this is triage, not a separate report unless the user requested one. Across a document set, prioritize the main reader journey and leave clean files alone. A per-paragraph idea map is for a selected difficult passage or deep revision, not a tax on every file.

- Optimize reference and API documentation for accuracy, findability, and use. Do not add novelty, expressive rhythm, or personal involvement to make it "interesting."
- Leave code blocks, inline code, identifiers, quotations, URLs, and link destinations unchanged unless the task includes substantive correction.
- Preserve Markdown, MDX, Quarto, roxygen, frontmatter, admonitions, and other document syntax. Do not reflow line wrapping outside edited passages.
- Keep headings stable when links or anchors may depend on them. If a heading must change, update its references.
- Preserve lists, tables, labels, and other navigation. Parallel facts in a reference entry do not need sentence-architecture variation.
- Verify factual claims against the implementation separately when the task includes factual review. In a prose-only revision, flag consequential unverified claims or ambiguities rather than silently settling them.

## Apply the genre gate

The gate determines whether a feature is worth flagging as part of an LLM profile. Every genre still permits repair of a demonstrated local ambiguity or memory burden.

| Genre | Operational rule |
| --- | --- |
| **Chat, agent output, coding transcripts, status updates, commit and PR summaries** | Check all six Clark features plus telegraphic headlinese and private session jargon as profile candidates. Revise only after confirming the reader cost. |
| **READMEs, API and technical docs, release notes** | Flag unlikely wording and obscure personification. Treat long dependencies, noun stacks, and reduced relatives as local comprehension checks, not profile evidence. Apply the bloated profile with regard for technical nominalizations, conventional agency, and useful recaps. |
| **Essays, academic prose, articles, emails** | Use structural features as local craft diagnostics only. Nominalization, subordination, signposting, and involvement vary with the genre; do not force conversational compression or expressive novelty. |
| **Literary or strongly voiced prose** | Protect deliberate personification, unusual collocations, fragments, and formal experimentation. Revise only when the construction fails the author's apparent purpose. |

Clark et al. measured chat, coding-agent sessions, and essays, not documentation itself. The docs gate is an extrapolation and an engineering safeguard, not a published finding about all docs. Established audience usage wins: *stage changes* is standard Git terminology, while *calendar it* may be novel jargon in a formal report. If the audience's usage is unknown and the choice matters, use the project glossary or flag the uncertainty.

## Pass 1: Read and diagnose

Read the whole text before editing. Identify the intended reader, what they came to understand or do, the main point, and the author's register. If a human writing sample is supplied, use it as a voice anchor for fidelity, not as a detector-evasion technique.

For a difficult passage or deep revision, map the ideas and their relations. Note the controlling idea and which claims are primary, supporting, conditional, contrasting, or explanatory. This map grounds the restoration pass.

Diagnose in this order:

1. **Request fit and substance:** Is the point delayed? Does the text say more than the task needs? If far too long, cut repeated or unrequested points rather than compressing every sentence.
2. **Idea hierarchy:** In continuous prose, can the reader tell what matters and how claims relate? Skip this diagnostic for deliberate lists, tables, and reference entries.
3. **Bloated profile:** Find empty framing, generic participial interpretation, action-hiding nominalizations, stock importance claims, false tradeoff avoidance, formulaic contrasts, phrasal piles, decorative bolding, repetitive question-style headings, and recaps that repeat rather than conclude.
4. **Over-compressed profile:** Use `references/psycholinguistics.md`, subject to the genre gate. Check for private jargon, missing parsing cues, dropped subjects or copulas, count-led fragments such as "Two findings, one significant," and undefined labels coined earlier in the session. The last three are craft signals, not established corpus findings.
5. **Flatness:** In continuous prose, find repeated sentence shapes, uniform cadence, generic abstraction, and missed opportunities to express a real relation or distinction.

For an audit, separate confirmed reader problems from protected constructions and matters of taste. Do not call something defective solely because it appears on a list.

## Pass 2: Revise for clarity and interest

Work at the highest useful level permitted by the editing depth. Fix idea structure before sentence structure, and sentence structure before diction.

### Repair processing problems

- Put the focal action in the verb and keep subjects close to their verbs when separation creates memory load.
- Break ambiguous noun stacks into prepositional phrases or clauses. If their internal relations are unclear, preserve a neutral form or ask rather than guessing.
- Restore optional *that* only when a long clause, full noun-phrase subject, or likely misparse makes the cue useful.
- Replace a novel conversion or coined metaphor with the standard term or a literal description. When personification is ambiguous, establish the behavior before rewriting it.
- Protect conventional technical agency: *the function returns*, *Git refuses*, *the test fails*, and *the server accepts* are usually clearer than literalized paraphrases.
- Split a sentence when unresolved dependencies or competing emphasis overload it. Do not split merely because it is long.
- Expand telegraphic headlinese when missing subjects, verbs, articles, or relations make the reader reconstruct the update.
- Remove empty packaging and nominalized repetition only after checking that they carry no distinct claim.

### Restore semantic differentiation

Use the idea map to decide what belongs in a base clause and what belongs in a supporting clause or free modifier. Combine claims when a stated or unambiguously entailed relation deserves expression: cause, concession, condition, contrast, consequence, or elaboration. If several relations are plausible, keep neutral juxtaposition or flag the ambiguity. Keep claims separate when each needs independent emphasis.

Move between levels of abstraction supported by the source: controlling idea, fine-grained distinctions, and concrete support. Do not replace all detail with summary or inflate a detail into a broader claim.

For reference documentation, limit this restoration to hierarchy, relations, and necessary detail. Do not perform an interestingness pass.

### Restore purposeful variation where the genre permits

- Use plain sentences for direct claims and cumulative or subordinated structures when several aspects of an idea belong together.
- Begin with familiar material that links backward; place important new material where syntactic closure gives it emphasis.
- Vary sentence length and architecture because ideas vary. Use a short sentence for earned emphasis and a longer one for a relation worth keeping intact.
- Prefer precise, audience-familiar words at points of parsing difficulty. During revision, preserve apt novelty and images already present rather than introducing new ones. During drafting, an unexpected word or image is acceptable when it serves the genre and meaning.
- Preserve the author's actual stance, doubts, address to the reader, and function-word habits. Do not add second-person address, stock enthusiasm, or personal disclosure during revision.

The techniques in `references/psycholinguistics.md` are options, not templates. Passive voice, fragments, personification, long sentences, and expectation violations can succeed when their effects are intentional.

## Validate and stop

- Compare the result with the meaning ledger. Recheck negation, conditions, scope, certainty, evaluations, causal claims, event order, and attribution after combining sentences.
- Verify that each new connective expresses a stated or unambiguously entailed relation. Sentence combination must not manufacture causality.
- Check both profiles again. Inspect your replacements for patterns you yourself tend to produce; substitution often introduces the reviser's own dialect.
- Read whole paragraphs. Confirm that topics connect, emphasis lands as intended, and rhythm is neither monotonous nor artificially fragmented where rhythm matters.
- Confirm that the revision adds no unsupported content, deletes no claim silently, and retains necessary navigation.
- Surface unresolved ambiguities, possible claim losses, and substantive deletions of evaluations. Do not hide them in a "private" ledger.

If validation finds a regression, repair only the affected sentences and recheck them. If the idea structure failed, return to the idea map for that passage. Then stop; do not iterate phrase swaps to suppress every remaining tell.

## Draft new prose

1. Establish the reader, their situation, the main takeaway, and what the writing should enable them to do.
2. Gather actual substance: claims, distinctions, evidence, examples, and relations. Draft only what is supported.
3. Build an idea map. Give each part one job and arrange ideas in learning or decision order.
4. Draft with appropriate sentence architecture and levels of generality. A paragraph's point may culminate after its issue develops; do not force every paragraph into topic-sentence-first form.
5. Run both passes above. Drafting well initially does not eliminate explicit revision; instruction-tuned models can drift toward an informational register even when asked for a style.

## Output

Follow the user's requested format first. For a plain "improve this" request, return the revised text or edit the file directly, with notes only for unresolved ambiguities, possible claim losses, or other decisions the user needs to know about. For an audit, report findings in reader-impact order with locations and proposed repairs. If the user asks for both text and rationale, put the revision first and summarize only consequential changes.

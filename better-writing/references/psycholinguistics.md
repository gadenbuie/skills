# Psycholinguistic repair guide

Use these mechanisms to form hypotheses about reader effort. Confirm each hypothesis in context. Corpus studies describe populations; they do not establish that every instance is difficult or that matching a human average improves writing.

See [evidence.md](evidence.md) for source strength, study limitations, and claims that should not become revision rules.

## Empirically grounded processing diagnostics

Clark, Martin, and Mahowald (2026) connect six features to established processing research and measure their use in LLM output. The examples diagnose constructions; the repairs are directions, not automatic rules.

| Feature | Example and mechanism | Repair direction |
| --- | --- | --- |
| **Unattested or unlikely word combinations** | "eating its own **reader-patience budget**." Low-predictability wording can increase reading time; a private metaphor also requires interpretation. | Use a conventional expression that preserves the thought: "tries its own readers' patience." In expressive genres, keep an apt novelty when its meaning repays the effort; during revision, do not introduce a new one. |
| **Long syntactic dependencies** | A head and its dependent are separated by substantial material, increasing integration and memory demands. | Move related words together, make an interrupting clause separate, or split at a natural boundary. Do not split a clear sentence merely to reduce length. |
| **Reduced object relative clauses** | "the settings **the team responsible for the migration introduced**." Object relatives can be harder than subject relatives, and omitting *that* removes a parsing cue. | Restore *that* or *which* when the clause is long, its subject is a full noun phrase, or a garden-path reading is plausible. Leave short, clear, conversational relatives alone. |
| **Stacked noun compounds** | "**dataset schema migration failure notification handler**." Three or more nouns can leave bracketing and semantic relations ambiguous. | Unpack only the relations that are clear: "the handler for dataset-schema migration-failure notifications." If direction or bracketing matters and remains unclear, flag it rather than inventing "receives" or "reports." Retain conventional compounds. |
| **Novel denominal verbs** | "**calendar** it." Using a noun as a verb requires the reader to infer the intended event. | Use the standard verb phrase: "add it to the calendar." Protect conventional terminology for the audience. |
| **Inanimate subject with an animate verb** | "the parser **swallows** malformed input." A selectional-restriction violation can slow interpretation; in agent prose it may hide behavior. | Establish what happens before rewriting. If the source establishes silent discarding, say that; if not, flag the ambiguity. Protect conventional technical agency such as *the function returns*, *Git refuses*, and *the test fails*, as well as deliberate literary personification. |

Clark's coding counts *staging changes* as a denominal verb. This skill deliberately overrides that classification for Git documentation because *stage changes* is established terminology. The disagreement illustrates why a corpus feature cannot authorize an edit by itself.

### Detecting unlikely wording without a corpus

An LLM cannot reliably introspect n-gram frequency. Use contextual tests instead:

- Would a practitioner in this domain say the phrase without explaining it?
- Does it appear in the project's documentation, glossary, code, or established terminology?
- Was the label coined earlier in this session, leaving the reader without a stable definition?
- Does the metaphor have a clear literal relation, or must the reader invent one?

Prefer the project's term or define a necessary new term. Do not reject a phrase merely because it sounds unfamiliar to you.

### Genre scope and source attribution

Clark reports that structural effects are strongest in chat and coding-agent sessions and smallest in essays. A separate, unreviewed deslop spaCy evaluation on 150 Graphite topics found reversals for some structural metrics in noisy human web text; that is deslop's result, not Clark's.

In documentation, essays, and academic prose, use dependency length, noun stacks, and reduced relatives only as local readability diagnostics. Unlikely wording and obscure inanimate-agent constructions remain candidates across the studied settings. Documentation itself was not a Clark corpus, so its gate is a cautious extrapolation.

### Optional function words

Do not restore every omitted *that*. Deletion is normal in involved, conversational registers. Restore it when it prevents a misparse or reduces real integration difficulty. This fits the UID work by Levy and Jaeger: optional function words are more useful when the upcoming clause would otherwise be difficult to predict.

### Related over-compression candidates

Count-led verbless fragments ("Two findings, one significant."), dropped copulas or subjects, telegraphic bullets, and private in-session labels belong in the same craft diagnostic: what must the reader reconstruct? Deslop marks the count-led pattern as **inferred, not measured**. Treat these as prompts to restore necessary structure, not as established LLM corpus markers.

## Features of the bloated, informational profile

Reinhart et al. (2025) found that instruction-tuned models drifted toward an informational register even when their continuation prompt asked them to match the source's style. Independently, the survey by Terčon and Dobrovoljc (2025) synthesizes evidence for formal, impersonal, informational model prose; it does not itself test style prompting.

Check for:

- **Present-participial tails:** a sentence adds ", highlighting..." or a similar clause that supplies only generic interpretation. Delete the tail or state its specific implication. Keep participial modifiers that perform real semantic work.
- **Nominalizations:** abstract nouns displace the sentence's action. Restore the verb when that clarifies the thought; keep nominalizations that name an established concept or provide a useful backward link.
- **Subject *that*-clauses and phrasal coordination:** heavy packaging can delay the predicate or hide relations in noun-phrase lists. Reinhart found these in its GPT-4o/Llama 3 setting, but deslop's later Graphite validation did **not** find subject *that*-clauses to be a current cross-model tell. Use only the local comprehension test.
- **Genre-inflated evaluation:** model- and era-specific vocabulary may announce importance without earning it. Do not recycle old hallmark-word lists; inspect whether this text supplies a mechanism, result, or measure. If an evaluation is the author's actual claim, preserve or flag it rather than silently deleting it.
- **Formulaic rhetoric:** importance flags, tradeoff dodges, corrective contrasts, triads, and mirrored openings and endings recur in several current checks. Their cross-model durability varies. Repair the underlying relation, but retain a stock construction when it expresses the content clearly.
- **Document-shape habits:** repetitive question-style headings and decorative boldface can substitute for information hierarchy. Preserve useful headings, navigation, and emphasis; frequency varies by genre and model family.
- **Low involvement and undifferentiated stance:** neutral, impersonal prose suits much reference documentation and may flatten an essay, letter, or narrative. Recover only the author's actual stance.

A text can contain both profiles. Removing a participial tail may leave a noun stack; restoring function words may create bloated paraphrase. Re-read the whole sentence after each structural edit.

## Prediction and information density

Readers use context to predict upcoming language. Highly unpredictable wording can increase processing effort, but skilled writing is not uniformly predictable. Research on information density and neural text generation supports a balanced practical lesson:

- Use familiar wording and clear cues where the reader resolves structure or learns a concept.
- Preserve apt novelty where it carries a distinction, image, or insight worth noticing. Add new imagery only in drafting, never as a revision trick.
- Avoid long stretches in which every phrase is predictable but adds little meaning.
- Avoid clusters in which unfamiliar terms, structures, and abstractions arrive together.

Do not maximize or randomize surprisal. Results for mean surprisal and its variance differ across models and genres. "Vary the information" means give ideas the space and prominence their relations require, not chase a numerical distribution.

# Craft frameworks

The following frameworks supply revision procedures. They are not corpus findings or experimentally validated ratios.

## Reader expectations: Gopen's structural diagnostics

George Gopen's reader-expectation framework helps choose where information belongs.

### Topic position: orient the reader

The opening of a sentence, through its grammatical subject, should help answer:

1. Whose or what story is this?
2. How does this sentence connect to the previous one?

Prefer familiar material before new material when that order reflects the reader's knowledge. Repeat a term when a synonym would suggest a nonexistent distinction. A paragraph can retain one topic while adding information, or move a previous sentence's new information into the next topic. Neither pattern is mandatory.

### Stress position: place emphasis at closure

A moment of full syntactic closure gives prominence to the material arriving there. Put important new information there when the sentence's purpose calls for emphasis. Do not end on a minor qualification while the main result sits in the middle.

Move information structurally before reaching for boldface. Preserve intentional suspense and necessary qualifications.

A sentence is too long when it has more stress-worthy candidates than available Stress positions. It may be too short when it has no viable candidate for emphasis. These criteria are more useful than a word limit when deciding whether to split or combine.

### Action, distance, and comparative weight

Readers generally expect action in the verb and the subject to meet its verb without a long interruption. Diagnose nominalizations and dependencies by asking whether those expectations are frustrated without purpose.

A sentence weighs more than an independent clause, which weighs more than a dependent clause, which weighs more than a phrase. Give the controlling claim the grammatical weight it deserves; subordinate supporting material without burying a necessary condition or caveat.

### Issue and point

A paragraph's issue is the territory it develops; its point is where the development arrives. The point need not appear in an opening topic sentence. It often belongs at the end of the issue, after the reader has the context needed to understand it.

## Generative rhetoric: rebuild the idea architecture

Francis Christensen's generative rhetoric supplies a positive alternative to flat prose. The **cumulative sentence** is the umbrella form: a base clause developed by free modifiers. Coordinate, subordinate, and mixed patterns describe how modifier levels are sequenced. The local `writing-edit-prose` skill also labels an **inverted** adaptation that places modifiers before the base clause; do not attribute that label directly to Christensen.

For a difficult passage:

1. List its atomic claims without changing their content.
2. Choose the controlling idea.
3. Decide which claim deserves the base clause and which claims explain, qualify, contrast, or extend it.
4. Select an architecture that encodes those relations and comparative weights.
5. Compare with the source: is the result more faithful and revealing, or merely longer?

Useful options include:

- **Plain:** one independent claim for orientation, direct response, or earned emphasis.
- **Coordinate:** free modifiers develop parallel aspects of the base clause.
- **Subordinate:** successive modifiers add increasingly specific information.
- **Mixed:** parallel development followed by deeper qualification or elaboration.
- **Inverted adaptation:** modifiers establish context before the base clause arrives, if the delay helps rather than overloads.

A **free modifier** adds detail without becoming the sentence's main grammatical spine. It may be a participial phrase, prepositional phrase, absolute phrase, or another construction. This is why "remove participial clauses" is bad advice: remove an empty tail, but keep a modifier that performs semantic work.

Do not assign quotas. Variation follows the shape of the thought.

## Levels of generality: restore depth without inventing it

Christensen's levels of generality help differentiate ideas rather than merely redistribute words.

For each difficult paragraph, check:

- **Controlling idea:** what is the paragraph ultimately saying?
- **Distinctions:** what conditions, contrasts, limits, or components keep that idea precise?
- **Concrete support:** what supplied example, detail, observation, or evidence makes it intelligible?

During revision, all three must come from the source. If one level is absent, work with what remains or tell the user what source material would strengthen the paragraph. During drafting, build these levels from the user's notes and verified material. Abstraction explains what details mean; detail keeps abstraction answerable to reality.

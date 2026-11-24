# Evidence review

This reference separates empirical findings from the craft frameworks used to apply them. Corpus differences describe populations, not the quality of an individual sentence. Human frequency is not an editing target, and authorship detection is outside this skill's scope.

Two inputs informed this review: [deslop's `references/research.md`](https://github.com/etodanik/deslop/blob/main/references/research.md) and a separate user-supplied research handoff. Source details below were checked against primary records or authoritative publication listings, except Graphite, which is explicitly reported through deslop's secondary summary. Deslop's own scanner evaluations are identified as such rather than attributed to the papers it summarizes. Strength labels concern support for a corpus finding, not proof that a revision will improve a particular text.

## Core evidence

### Informational and rhetorical register: strong for the studied models

**Reinhart et al. (2025), "Do LLMs write like humans? Variation in grammatical and rhetorical styles."** PNAS 122, e2422455122. [DOI](https://doi.org/10.1073/pnas.2422455122) · [arXiv](https://arxiv.org/abs/2410.16107)

The study compares parallel human and model corpora using Biber's lexical, grammatical, and rhetorical features. For the GPT-4o and Llama 3 variants studied, instruction-tuned output diverges from human text toward an informational register. Notable findings include more present-participial clauses and nominalizations, with model-specific differences in other features. Base and instruction-tuned models differ sharply, and prompted style matching does not eliminate the register shift.

**Operational consequence:** use an explicit revision pass. Check participial tails, nominalizations, phrasal coordination, and genre fit. Subject *that*-clauses belong to Reinhart's studied GPT-4o/Llama 3 setting, but deslop's later Graphite validation did not find them to be a current cross-model tell; use only a local comprehension check. Do not assume that "write casually" or "match this style" removes the need for revision.

**Limits:** the results are strongest for the models, prompts, languages, and genres studied. They do not show that every participial clause or nominalization is undesirable. Agentless passives were less common in GPT-4o, so "LLMs overuse passive voice" is not a supported general rule.

### Survey-level regularities: strong but historically and linguistically bounded

**Terčon and Dobrovoljc (2025), "Linguistic Characteristics of AI-Generated Text: A Survey."** [arXiv:2510.05136](https://arxiv.org/abs/2510.05136)

The survey synthesizes 44 studies. Recurring findings include a formal, impersonal, informational style; repetition; lower lexical diversity in many studies; and differences in grammatical and discourse features. The literature is concentrated on English and the GPT family, and several findings vary by model and genre.

**Operational consequence:** inspect register, repeated templates, and stance as well as individual words. Use a supplied human voice sample when available. The reason is voice fidelity, a craft goal—not the detector-performance changes reported in some rephrasing studies.

**Limits:** older lexical findings can reverse in newer models. A survey-level difference does not establish contextual appropriateness.

### Processing difficulty and over-compression: promising, large, new preprint

**Clark, Martin, and Mahowald (2026), "Why is AI-generated language so hard to understand?"** [arXiv:2610.29162](https://arxiv.org/abs/2610.29162)

The paper measures six features grounded in processing research: unlikely n-grams, long dependencies, reduced object relatives, stacked nouns, denominal verbs, and inanimate subjects with animate verbs. Across nine frontier and near-frontier models, unlikely n-grams and inanimate-agent constructions are elevated relative to human comparisons. Most models also show more long dependencies, noun stacks, and reduced object relatives in conversational settings. Round-trip translation supplies a same-meaning paraphrase control, and a small-model experiment shows that a length penalty can drive categorical preference for shorter optional forms.

**Operational consequence:** diagnose the six features directly. Pay particular attention to missing parsing cues and compressed private jargon in chat, coding, and agent output.

**Limits:** this is a new preprint, not a replicated literature. Clark reports smaller structural effects in essays. A separate, unreviewed deslop spaCy evaluation on 150 Graphite topics found reversals for some structural metrics in noisy human web text; that is not a Clark result. The length-penalty experiment is a proof of concept in one small model, not a complete explanation of every production model. Treat the corpus findings as moderate-strength guidance and the underlying processing mechanisms as reasons to inspect local difficulty.

### Current lexical and rhetorical tells: large practitioner corpus, genre-limited

**Druck, Paredes, and Smith (2026), "AI Tells." Graphite.** The study is summarized and evaluated in [deslop's evidence base](https://github.com/etodanik/deslop/blob/main/references/research.md#druck-paredes--smith-graphite-sept-2026-ai-tells-graphiteioresearchai-tells).

The matched web-article corpus compares 10,000 pre-ChatGPT articles with same-topic, length-matched articles from nine models. It finds substantial model and version drift in individual tells. Graphite's sign-stable results include longer words, flatter sentence-length distributions, and several other distributional features. Em dashes, classic hallmark vocabulary, lexical diversity, and several popular tells flip across models or versions.

Deslop's own regex evaluations, rather than Graphite alone, support participial tails, importance flags, and tradeoff-dodging frames across its Graphite and ELEPHANT checks. Contrast frames were not universal in ELEPHANT and should not be called durable. Deslop also evaluates repetitive question-style headings and boldface, with genre- and model-specific exceptions.

**Operational consequence:** prefer register-level diagnosis over token bans. Importance claims, false tradeoff avoidance, formulaic contrasts, repetitive question-style headings, and decorative bolding deserve contextual checks, not automatic edits. Never treat a single hit as evidence of poor writing or machine authorship.

**Limits:** this is practitioner research on web articles, not peer-reviewed psycholinguistics. The human baseline, prompts, and genre constrain transfer. Its tell frequencies should not become target frequencies for chat, documentation, advice, or literary prose.

## Information density and variation

**Levy and Jaeger (2007), "Speakers optimize information density through syntactic reduction."** NeurIPS 19. [DOI](https://doi.org/10.7551/mitpress/7503.003.0111)

**Jaeger (2010), "Redundancy and reduction: Speakers manage syntactic information density."** Cognitive Psychology 61(1), 23–62. [Open-access record](https://pmc.ncbi.nlm.nih.gov/articles/PMC2896231/)

Uniform Information Density (UID) proposes that speakers tend to distribute information across the signal in ways that avoid sharp processing peaks. Syntactic reduction is one place to study that tendency.

**Meister, Cotterell, and Vieira (2020), "If beam search is the answer, what was the question?"** EMNLP. [ACL Anthology](https://aclanthology.org/2020.emnlp-main.170/)

This work links beam-search decoding to uniform information density in neural machine translation. It is evidence about decoding and NMT, not a general human-versus-chatbot quality comparison.

**Holtzman et al. (2020), "The Curious Case of Neural Text Degeneration."** ICLR. [OpenReview](https://openreview.net/forum?id=rygGQyrFvH)

This work shows that likelihood-maximizing decoding can produce bland, repetitive text and that human text contains substantial variation in token probability. It concerns decoding behavior, not a license to inject unpredictable wording during editing.

**Operational consequence:** avoid both processing spikes and empty stretches of predictable packaging. Use predictable cues at points of structural difficulty and apt novelty where it carries meaning. Vary sentence architecture when the relations between ideas differ.

**Limits:** mean surprisal and surprisal-spread findings in deslop's later validation vary by model and genre. UID itself does not prescribe higher variance, and the verified sources do not justify a numerical burstiness or surprisal target. The separate user-supplied handoff's broad claim that human text has higher mean and variance in surprisal is therefore not used as a rule.

## Additional sources from the user-supplied handoff

These sources were named in the user's separate handoff, not in deslop's `research.md`.

### Academic abstracts: useful observations, internally mixed results

**Zou, Kuek, Ng, and Cheng (2026), "Comparative analysis of text readability and writing styles in AI-generated vs. Human-written academic abstracts."** PLOS ONE 21(4), e0343163. [DOI](https://doi.org/10.1371/journal.pone.0343163)

Across 150 human abstracts and 150 paired AI-generated abstracts in linguistics and computer science, the paper reports lexical-density medians of 66.30% for AI and 63.70% for humans. Expert reviewers also describe less differentiation between research components in AI summaries.

**Why it does not supply a simple rule:** the quantitative section interprets readability indices as showing longer, more complex AI sentences, while the expert-evaluation discussion describes shorter, simpler AI sentences. The paper also appears to repeat 63.70% in two different metric comparisons. These internal tensions make the handoff's general "shorter, flatter sentences" claim too uncertain to operationalize. Lexical density is not a target.

### Literary non-style: limited preprint, no verified ideas-per-word result

**Massaro (2026), "Literary Non-Style in LLM-Generated Text."** [arXiv:2607.17228](https://arxiv.org/abs/2607.17228)

The preprint analyzes distributions of n-grams and argues that style and semantic range cannot be cleanly separated. Its qualitative focus supports inspecting repeated higher-order templates rather than isolated words.

**Limits:** the checked abstract and study description do not establish that humans express more ideas per word under a fixed word limit. That claim is not used. Repetition can also be deliberate and rhetorically effective.

### Conceptual representations: indirect evidence only

**Shani, Soffer, Jurafsky, LeCun, and Shwartz-Ziv (2025; revised 2026), "From Tokens to Thoughts: How LLMs and Humans Trade Compression for Meaning."** [arXiv:2505.17117](https://arxiv.org/abs/2505.17117)

Using categorization benchmarks and embeddings from more than 40 models, the paper reports broad alignment with human category boundaries but weaker fine-grained semantic distinctions. It argues that model representations compress more aggressively at a cost to contextual nuance.

**Limits:** this is a study of conceptual representations, not a comparison of abstraction in produced prose. It offers a hypothesis about lost nuance, not direct evidence for an editing technique. The skill's "controlling idea → distinctions → concrete support" procedure is a craft response, not a validated intervention derived from this paper.

## Craft frameworks used in the skill

**George Gopen, reader-expectation theory.** Gopen's work, including "The Science of Scientific Writing" and *The Sense of Structure*, supplies the Topic position, Stress position, action-in-the-verb, and subject–verb proximity diagnostics. These are rhetorical principles informed by a theory of reading. Use them to reason about emphasis and information order, not as experimentally established thresholds.

**Francis Christensen, generative rhetoric.** Christensen's cumulative sentence—a base clause developed by free modifiers—and its coordinate, subordinate, and mixed modifier sequences supply a generative way to rebuild flat prose. His levels of generality also inform the controlling-idea, distinctions, and concrete-support procedure. The local `writing-edit-prose` adaptation adds the label *inverted*. These are composition techniques, not corpus features or empirically validated ratios. The local skill's fixed presets and mandatory rewrites are deliberately not imported; its idea mapping and comparison against the original are the useful parts.

**Grice's maxims.** Quantity, Relation, Manner, and Quality provide a pragmatic vocabulary for request fit: excessive length, unrequested material, obscure packaging, and unsupported claims. They help evaluate appropriateness relative to the reader's task, which pooled human frequencies cannot determine.

## What the evidence does not authorize

- banning a fixed vocabulary, punctuation mark, sentence length, or grammatical construction;
- restoring every optional *that*;
- converting every personification or denominal verb into literal language;
- maximizing lexical diversity, ideas per word, surprisal, or sentence-length variance;
- forcing Christensen sentence types or a target ratio of long and short sentences;
- adding anecdotes, opinions, examples, or emotional language to seem human;
- repeating tells-only passes after the confirmed reader problems are resolved, merely to make a detector stop matching;
- inferring authorship or factual accuracy from style.

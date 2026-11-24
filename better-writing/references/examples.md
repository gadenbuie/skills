# Worked examples

These examples calibrate the two-pass workflow. They are not templates to apply mechanically.

## 1. Bloated packaging becomes clear claims with distinct emphasis

**Before**

> The implementation of memoization in the parser is a crucial improvement, reducing repeated computation and highlighting the importance of efficient design. Large inputs are common, so repeated computation is costly. The improvement is not just about speed. It is about predictable latency.

**After**

> Large inputs are common, so repeated computation is costly. Memoization reduces that work in the parser. It improves speed, but its larger benefit is predictable latency.

**Diagnosis:** the first sentence packages the action in a nominalization and adds generic importance language. The corrective contrast contains a real emphasis: predictable latency matters more than raw speed.

**Repair:** the frequency premise, the causal relation, and *reduces* all survive; the revision does not strengthen them to *avoids*. Predictable latency retains the final Stress position. If *crucial* represents an evaluation beyond the stated benefits, surface its deletion rather than treating it as automatically empty.

## 2. Unpack a noun stack without guessing its relations

**Before**

> The dataset schema migration failure notification handler silently discards malformed payloads.

**After**

> The handler for dataset-schema migration-failure notifications silently discards malformed payloads.

**Diagnosis:** the noun stack obscures which noun modifies which. The behavior is already literal, so this example needs no personification repair.

**Repair:** the neutral preposition *for* avoids inventing a sender or receiver. If the documentation must specify whether the handler sends or receives the notifications, ask or inspect the implementation. Do not turn it into a handler that "reports" failures merely because that reading sounds natural.

## 3. Restore a parsing cue selectively

**Before**

> The settings the team responsible for the migration introduced last month override the defaults the service uses during recovery.

**After**

> The settings that the team responsible for the migration introduced last month override the defaults the service uses during recovery.

**Diagnosis:** the first reduced object relative follows a full noun phrase and delays resolution of the clause. The second relative is shorter and clear.

**Repair:** only the first clause gains *that*. The original noun phrase remains unchanged; a demonstration of relativizer restoration should not smuggle in a second paraphrase.

## 4. Combine only an entailed explanation

**Before**

> The cache stores previous responses. Responses can become stale. Entries expire after ten minutes. The timeout does not guarantee freshness. An upstream service can change before the timeout ends.

**After**

> The cache stores previous responses, and its entries expire after ten minutes. An upstream service can change before the timeout ends, so an unexpired response can still be stale; expiration does not guarantee freshness.

**Diagnosis:** the source separates a behavior, its limit, and the explanation into similarly weighted assertions.

**Repair:** the upstream change unambiguously entails that an unexpired response can be stale, so making that relation explicit does not invent causality. The revision preserves *an upstream service*, the ten-minute quantity, and the absence of a freshness guarantee. It adds no new claim that expiry "limits" staleness.

## 5. Preserve both state-update claims

**Before**

> The editor tracks the cursor position. It stores the selection separately. This distinction matters because deleting a selection changes the text. Moving the cursor does not. The two operations need different state updates.

**After**

> The editor tracks cursor position separately from the selection. Deleting a selection changes the text; moving the cursor does not, so the two operations need different state updates.

**Diagnosis:** the source repeats similar sentence frames, but its explanation and distinction are worth retaining.

**Repair:** the revision preserves the reason for separate state and the claim that **both** operations need state updates. It does not turn "moving the cursor does not [change the text]" into "moving the cursor does not [need a state update]."

## 6. Leave clear, calibrated prose unchanged

**Before and after**

> The initial results suggest that the optimization may reduce latency for small requests, although the benchmark did not test every workload.

**Diagnosis:** the sentence is clear, appropriately uncertain, and scoped to small requests.

**Repair:** none. Replacing *although* with *but* or *test* with *cover* would be churn, and removing *suggest* or *may* would change the claim. A no-op is a successful revision outcome.

## 7. Expand telegraphic headlinese instead of compressing further

**Before**

> Two findings, one significant. Timeout fix merged. Migration handler retry gap remains. Calendar the follow-up.

**After**

> There are two findings, and one is significant. The timeout fix has been merged. The migration handler still has a retry gap. Add the follow-up to the calendar.

**Diagnosis:** omitted subjects, copulas, and articles force the reader to reconstruct ordinary sentence structure; *calendar* is a novel conversion for a general audience.

**Repair:** the revision is longer because it restores the missing structure. It does not invent who produced the findings or merged the fix. If *retry gap* is private session jargon, define it from the surrounding context or flag it rather than guessing at the missing behavior. Count-led headlinese is a craft diagnostic here, not a measured universal LLM feature.

## 8. Protect deliberate figurative language

**Literary source**

> The house remembers every storm.

Do not revise this merely because an inanimate subject takes an animate verb. In a literary passage, the personification may carry point of view, memory, or atmosphere. In an incident report, "The monitoring service remembers every storm" would need clarification from the implementation or surrounding text before it could become a literal description.

The feature prompts inspection of interpretation and genre. It is not a ban. Conventional technical agency also stays: *the function returns*, *Git refuses*, and *the test fails* need no literalized paraphrase.

## 9. When the source lacks substance

**Source**

> This innovative approach represents a significant step forward, highlighting the transformative potential of thoughtful implementation.

There is no supported mechanism, result, agent, or object of evaluation to recover. Do not add a benchmark, customer story, personal opinion, or concrete example to make the sentence interesting.

For drafting, ask for the missing substance: what changed, for whom, by what mechanism, and with what evidence? For revision, report that the evaluation is unsupported by the surrounding text. If this is the author's opinion or persuasive claim, preserve that stance unless the user authorized substantive deletion; if it is empty framing in context, explain why you removed it.

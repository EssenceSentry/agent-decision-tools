---
name: define-success-before-coding-or-research
description: Use at the start of a feature, bug fix, refactor, experiment, or research investigation. Before editing code or analyzing results, turn the request into an observable outcome, construct a case where the obvious check would pass despite a wrong answer, and use it to choose what to build or measure first.
---

# Define success before coding or research

Start with the decision the user is trusting you to make. Look at one actual caller, record or prior result to see what happens today. In the existing issue, notebook or conversation, capture the parts of this sentence that change the work:

> A person using ___ needs to be able to ___. Today we see ___. Both success and a plausible failure would produce ___. They would differ on ___, so the first thing to try is ___.

If you cannot fill in the difference, find two concrete cases that the current evidence treats alike but the user would want handled differently. Put them side by side. This often changes the implementation, the data you collect, or even which question you can answer. For a straightforward task with an adequate existing check, use it and proceed.

## For software, build the pair at the public boundary

1. **Trace one real example to the consumer.** Identify what the caller can read, see or do. Counts, logs and successful return codes can agree while the wrong records reach the caller. Derive the expected values from the input and the user's contract, independently of the helper being changed.
2. **Change one fact that should matter.** Look for a distinction the implementation could erase, such as identity versus equal contents, current versus historical state, or a durable write versus its acknowledgment. Include the neighboring case that should still work after a fix. Together these cases rule out an easy but overbroad fix.
3. **Exercise the risky boundary first.** Run the pair through the ordinary caller. For a repair, capture the failing observation before editing when feasible. If existing tests already pass, inspect what their fixtures always supply or their doubles silently accept. Vary that assumption or move the check to the real consumer.

**Example.** “Let me resume an interrupted import.” Interrupt immediately after saving one record and before recording progress, then restart with the same operation ID. Expect one saved effect. Now submit identical contents under a genuinely new operation ID and expect a second effect. A clean restart misses the first failure. Deduplicating by contents breaks the second case. These checks tell you to inspect where operation identity and its effect become durable.

## For research, construct two explanations that fit the headline

1. **Define the comparison before opening decisive data.** Name the population, unit and quantity to estimate. For a decision, identify what result changes the action. For exploration, state the pattern you are looking for and reserve fresh evidence for a subsequent confirmation.
2. **Give the rival explanation numbers or a distinct prediction.** Ask how selection, timing, missing outcomes or another plausible mechanism could produce the observed pattern. Work out what each explanation predicts for a particular observable. If the available records cannot distinguish them, narrow the claim or identify the measurement that would.
3. **Find the smallest observation that could settle the decision.** Where possible, bound the answer using known totals and solve for the unknown value at which the action flips. If every plausible value gives the same action, stop. Otherwise investigate that unknown first. Treat bounds from missing information separately from sampling uncertainty.

**Example.** A team will extend a pilot if the completion rate among all assigned accounts rises by at least 3 percentage points. The old cohort had 70 completions in 100. The new cohort shows 64 completions among 80 observed accounts, with 20 outcomes missing. The observed rate rose from 70% to 80%, but the new cohort's full rate could be 64% to 84%. It takes 9 more completions to reach 73%. Recovering 9 completions settles the rule in favor. Recovering 12 failures makes it unreachable. This gives the analyst a targeted records request and an early stopping rule. The arithmetic describes these cohorts; a causal claim needs evidence about how accounts entered them.

## Use the result

Carry the decisive case through the work. On a failed check, identify which assumption it rules out and change the design or conclusion. On a correction or handoff, retain the original expectation, the observed result and the input or command that produced it. Recheck the assumption the new evidence challenges. Finish with what the user can do or conclude, and name any missing observation that could still change that answer.

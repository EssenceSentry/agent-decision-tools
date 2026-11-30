---
name: investigate-cause-and-effect
description: Use when someone asks what caused a change, how much a rollout helped, what would happen under an intervention, or which policy would improve outcomes. Start before choosing a model or proposing a test. Inspect who received which action and why, find a defensible comparison, then estimate the effect or bound what the evidence supports. A request for an observed count, rate or forecast alone can be answered directly.
---

# Investigate cause and effect

**Translate the action into a comparison.** Who was eligible, at what instant, for which two feasible strategies? Specify the outcome, horizon, unit and target population. Distinguish offering an action from receiving it. A policy that changes a dose relative to what someone would have chosen is a different intervention from setting the same dose for everyone. For a retrospective “why,” turn each plausible explanation into a prediction about where, when or for whom the change should appear.

**Find out how decisions were actually made.** Trace a unit from eligibility through assignment, overrides, receipt and outcome. Read the allocation rule, its effective date and the inputs available at the time. If a report conflicts with the ledger, reconcile them. Mark variables that first exist after assignment. Ask which unrecorded information a decision-maker could see, which units share exposure, and whether the alternative action ever occurred in comparable circumstances.

**Pick a design from that evidence.** Open the matching guide for the comparison, its assumptions and a Python or R implementation where useful.

| What the records reveal | What to investigate |
|---|---|
| An invitation lottery, threshold, rollout calendar, unaffected comparison series, or credible pretreatment adjustment set | [Experiments and observational comparisons](references/assignment.md) |
| Today's action changes tomorrow's eligibility, measurements or next action. The proposed policy changes a dose or acts repeatedly | [Repeated decisions and policy evaluation](references/sequences.md) |
| A credible design is noisy or high-dimensional, past trials and observational data coexist, or different groups may benefit | [Estimation, precision and transfer](references/estimation.md) |
| The decision depends on missing outcomes, hidden information, weak support, or disagreement between plausible mechanisms | [Sensitivity, bounds and robust decisions](references/limits.md) |

**Make the comparison earn its interpretation.** Compute the simplest design-consistent contrast available. Give its units, population and uncertainty at the level of assignment or dependence. Try to break the most consequential assumption with the available records. A passing placebo or balance check can reveal compatibility; the causal assumption still needs a substantive argument. If two mechanisms fit the observations and imply opposite actions, show the decision under both. If the evidence settles a narrower decision, make it.

**Report what someone can act on.** Give the estimate or bound, the comparison that produced it, the assumption on which the action turns, and one observation that could overturn it. Where a new experiment would help, specify what to vary, in whom and for how long. Use a method name only when its particular design or computation changes the answer.

# Templates

Copy one, then fill in each bracket. Each section's opening line should give the reason to care. See [guide.md](guide.md) for what each part needs.

## Brief (fill in before drafting)

```markdown
**Brief:** For [reader + what they already know], show [what happens / how to do it] so they can [testable outcome].

- Reader (role + how close to this knowledge):
- Why they're reading / what they're in the middle of:
- Post type: TIL | tutorial | explainer | debugging | design decision | performance study | build/rewrite retrospective
- Scope:
- Non-scope:
- Prerequisites (specific):
- Tools & versions:
- Access / permissions:
- Time & cost:
- Central example / scenario:
- Key evidence I have (outputs, traces, diffs, numbers):
- Ending: the action / diagnostic / decision rule, and the conditions where it holds:
```

## Generic skeleton (works for most types)

```markdown
# [The question, outcome, or surprising finding]

[Concrete situation and why it matters. State the payoff, and give away the finding if it's an investigation.]
[Reader's starting knowledge or setup, if it affects the answer. Time/cost if hands-on.]

## [The example that makes the question concrete]
[Show the input, symptom, baseline, or desired behavior.]

## [The mechanism, action, or decision that matters]
[Walk through the decisive detail: code, trace, or comparison.]
[Interpret the evidence. Say what it shows and what uncertainty remains.]

## [How the reader can check or apply the result]
[Expected output, a second case, or a decision rule.]
[The condition that would change your conclusion.]
```

## TIL

```markdown
# TIL: [the specific thing, phrased as what it does]

[One or two sentences: the situation where you needed it.]

    [command or snippet]

    [its output]

[One line on why it works, or the gotcha.]
```

## Hands-on tutorial

```markdown
# How to [achieve outcome] with [tool] on [platform]

[What you'll have at the end, ideally a screenshot or output of the finished behavior, and why it's useful.]

## Prerequisites
- [specific prior experience, e.g. "deployed at least one Lambda function"]
- [tool + version]
- [access/permissions]
- Time: [~N min]. Cost: [~$N if left running].
- Not covered: [non-scope]

## Step 1 — [Verb phrase]
[Why this step is needed.]
In [location], [imperative action]:

    [exact command — runnable as written; placeholders like <your-bucket> explained below]

[What the command does. What to replace each placeholder with.]
You should see:

    [expected output]

[If you see <error>, it means <cause>; fix it by <action>.]

## Step 2 — [Verb phrase]
...

## Verify it works end to end
[One final check from the reader's starting point.]

## Conclusion
[What they built, and one or two concrete next steps.]
```

## Concept explainer

```markdown
# Why [surprising behavior] happens in [system]

[Familiar case the reader has seen. "Ever used X? Then you've seen Y."]

## [The familiar case, concretely]
## [The surprising behavior] — [show it]
## [The mechanism] — [trace one input through it]
## [A second case] — [ask the reader to predict, then show]
[What the mechanism doesn't cover.]
```

## Debugging investigation

```markdown
# [Symptom phrased as a puzzle, e.g. "Why one retried job wrote two results"]

[Symptom + impact + the cause in one sentence + the observation that proved it.]

## [Where the symptom showed up]
## [Plausible causes] — [and why each was plausible]
## [The test that told them apart] — [the decisive observation]
## [The fix] — [the diff, and why these lines change behavior]
## [Verifying the fix] — [replay the same triggering case; show the outcome]
## [What to check first next time] — [diagnostic + the conditions where it applies]
```

## Design decision

```markdown
# When to choose [A] over [B] for [goal]

[The goal, the constraint that made it hard, and the choice you made.]

## [Goal and constraints]
## [The credible alternatives] — [each given a fair hearing]
## [The trade-off that decided it] — [evidence]
## [What we chose and what it cost]
## [When we'd switch] — [the changed constraint that would favor the other option]
```

## Performance study

```markdown
# [Result with numbers, e.g. "From 25 to 245 tokens/s: …"]

[The question. Headline result. Workload, hardware, and settings stated here.]

## Baseline ([value + unit])
[How it was measured. Variance, if it matters.]

## Step 1: [Fix the bottleneck] ([new value + unit])
[Evidence that this was the bottleneck: trace or metric with a takeaway caption.]
[The intervention. What exactly changed between runs.]
[New measurement. Attribute it to exactly what changed.]
[What the new measurement reveals → motivates the next step.]

## Step N: ...

## Limits
[Where the result stops applying: workload, hardware, accuracy trade-offs.]
```

## Build or rewrite retrospective

```markdown
# [How we built X / Why we rewrote X in Y], [and the headline result]

[The original pain, with stakes and numbers.]

## [Where things stood before]
## [Constraints we had to respect]
## [What we tried first, and why it failed]
## [The approach that worked] — [key design + code/diagram]
## [The result] — [numbers, before vs. after]
## [What I'd do differently] — [and who this approach does or doesn't fit]
```

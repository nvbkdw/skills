# How to Write a Technical Blog Post Engineers Can Use

A complete, step-by-step guide. It is self-contained: the advice from the source guides (AWS Builder Center, PostHog, Google's Technical Writing courses, Julia Evans, Simon Willison, DigitalOcean, Microsoft, *Writing for Developers*, and the PyTorch *GPT, Fast* post) is written out here, so you don't need to open them. Attribution is in the [Sources](#sources) section at the end.

---

## The core idea

A technical post is a promise. It promises a specific reader that after reading they will be able to **do**, **explain**, or **choose** something they couldn't before.

Three rules follow from that, and every step below applies them:

1. **Teach the gap, and only the gap.** What you need to teach is what the reader needs for the outcome *minus* what they already know. Anything outside that gap is padding. Anything missing from it is a hole.
2. **Every claim gets evidence the reader can inspect.** That means a command and its output, a trace, a diff, a number with units, or a counterexample. Interpret the evidence. Don't just assert the conclusion.
3. **Every section earns its place.** A reader should always know why the next section comes next. Give the reason to care first, then the information.

## The steps at a glance

| Step | You produce | Done when |
| --- | --- | --- |
| 1. Find a topic | A real question from real work | You'd send the post to an engineering friend, or your past self would have wanted it |
| 2. Write the brief | One sentence plus an assumptions block | Reader, starting point, outcome, and scope are all specific |
| 3. Choose the shape | A post type and its outline | The outline follows the reader's question, not the order you did things in |
| 4. Write the title, opening, and headings | A skeleton of the post | Reading only the title and headings tells the story |
| 5. Draft around evidence | The body | Every major claim has inspectable evidence with an interpretation |
| 6. Edit in three passes | A revised draft | It passes the reasoning, language, and mechanics checklists |
| 7. Test with a reviewer and land the ending | The final draft | A reviewer completed a concrete task, and the ending gives a rule the reader can act on |
| 8. Publish and share | A live post | Formatting checked in preview, shared where the reader actually is |

---

## Step 1: Find a topic worth finishing

**Start from a question someone asked while doing real work.** Good places to look:

- a debugging session or incident note
- a surprising benchmark result
- a code review comment that sparked discussion
- a question a teammate asked twice
- something you just built
- something you learned last week

**Prefer recent experience.** Something you learned last week usually makes a better post than something you mastered five years ago. Deep familiarity hides the steps a newcomer stumbles on. Write while you still remember what was confusing.

**Pick a subject you care about,** not one you expect to perform well. Readers can feel the difference.

**Apply two filters (PostHog):**
1. Is it interesting enough to write up and send to an engineering friend?
2. Would you have found it useful two years ago?

If either answer is yes, it's worth writing. You are more of an expert than you think, especially about your own experiences.

**Don't wait for something new or unique.** That pressure is a trap. Two forms are always available (Simon Willison):

- **TIL ("Today I Learned").** Write up anything you just figured out. The label promises no revelation and no full tutorial, just "here's what I learned, in case it helps." Most TILs take under 10 minutes. Learning something basic is worth writing up, no matter how senior you are.
- **Something you built.** Make "write about it" part of your definition of done. It doesn't matter if similar projects exist, because the experience of building it is yours. A few paragraphs plus a screenshot is enough. A GIF or short video is better, since running software rots and the image keeps showing what it did.

A third always-available form is **writing about something you found**: a tool, paper, or technique, with your own notes on why it matters.

**Size it honestly.** A small discovery may need only a question, a command, and its output. Expand it only when the reasoning, setup, or trade-off is itself worth learning.

---

## Step 2: Write the brief

Before drafting, write a brief. It decides what goes in and what stays out.

### 2a. Answer four questions (Google)

1. **Who is the reader?** Name a role, then go one level deeper and say how close they are to this knowledge. A role is only a first approximation. A "backend engineer" who used a queue last week and one who hasn't touched one in three years need different posts.
2. **Why are they reading?** What are they in the middle of?
3. **What do they already know?** Be specific.
4. **What should they be able to do, explain, or choose afterward?** Make it testable, for example "identify the two edge cases where the algorithm performs poorly."

**Write for one specific person** (Julia Evans): a coworker, a friend, or your past self. This keeps your assumptions about the reader *consistent*. A post that explains for-loops and then assumes the reader knows `malloc` has lost track of who it's for.

### 2b. Compress it into one sentence

> **For** [reader + what they already know], **show** [what happens / how to do it] **so they can** [testable outcome].

**Example brief:**
> "For a backend engineer who already understands queue retries, show how a worker can write the same result twice and how to verify that a fix leaves one stored result."

The brief tells you to skip the general introduction to queues. It also tells you exactly what the central example must demonstrate.

### 2c. State scope and assumptions

Write these down now. They usually appear in the post near the top.

- **Scope:** what the post covers.
- **Non-scope:** things a reasonable reader might expect that the post *doesn't* cover. Don't list unrelated topics.
- **Prerequisites, stated specifically.** Not "basic AWS knowledge" but "you've deployed at least one Lambda function."
- **Tools and versions** that affect the result (Python 3.11, Node 20, AWS CLI v2).
- **Access and permissions** the reader needs.
- **Time and cost.** For example, "about 30 minutes; roughly $2 if left running overnight."

Later, when editing, delete any section that doesn't serve the scope. If the draft keeps drifting into non-scope, either refocus the draft or change the scope statement deliberately.

---

## Step 3: Choose a shape that fits the question

A tutorial reader has a task in progress. A debugging-story reader wants to know how you found the cause. Pick the row closest to your reader's goal.

| Post type | Reader's question | Useful order | A satisfying ending means the reader… |
| --- | --- | --- | --- |
| **TIL / small discovery** | What's the trick? | Question → command or snippet → output → one-line why | can apply it right away |
| **Hands-on tutorial** | How do I get this working? | Finished behavior → prerequisites → actions with checkpoints → end-to-end test | can show that their own setup works |
| **Concept explainer** | Why does it behave this way? | Familiar case → surprising behavior → mechanism → second case | can predict the outcome of the second case |
| **Debugging investigation** ("bug hunt") | What caused this symptom? | Symptom and impact → plausible causes → test that tells them apart → fix → verification | knows which observation would narrow a similar investigation |
| **Design decision** | When should I choose A over B? | Goal and constraints → credible alternatives → deciding trade-off → choice | knows which changed constraint would favor the other option |
| **Performance study** | What improved, by how much, and why? | Workload and baseline → suspected bottleneck → intervention → measurement → limits (repeat per bottleneck) | can judge whether the result applies to their workload |
| **Build or rewrite retrospective** ("how we built it", "we rewrote it in X") | How did you build it, and was it worth it? | Original pain → constraints → approach and wrong turns → result with numbers → what you'd do differently | knows whether the approach fits their situation |

### Make it a story, not documentation

Every type except the pure TIL is stronger as a story. A story needs three ingredients (AWS):

1. **A person with a problem, a constraint, and something at stake.** Usually that person is you.
2. **A wrong turn.** Failed approaches are often worth more than the one that worked, and they build credibility. Keep a failed attempt when it rules out an explanation the reader would plausibly consider.
3. **An arc.** Something broke or was unclear, you went after it, and here is where it ended and what it cost.

PostHog's four-part skeleton is the same arc in compact form, and it works for most experience posts:

1. **Hook:** the surprising result or the pain.
2. **Context:** how things stood before, just enough for the reader to follow.
3. **Journey:** what you tried, what failed, and what worked. Put the takeaways *inside* the journey, not saved for the end.
4. **Resolution:** what actually changed, with specifics, numbers, or visuals.

### Choose how scenarios run through the post

- **One scenario throughout.** Best for tutorials and deep dives, because the reader builds a single mental model.
- **One main story plus small side examples.** Best for explainers.
- **A different scenario per section.** Best for "N ways to…" posts.

A good scenario is small enough to hold in your head and close enough to reality to feel familiar.

---

## Step 4: Write the title, opening, and headings together

Write these three as one unit, before the body. Together they are the post's skeleton.

### Title

Name the question, the outcome, or the surprising finding. A generic title like "Understanding message queues" could sit on a thousand posts. "Why one retried job wrote two results" belongs to this one.

### Opening paragraph

Assume many readers will read only the first paragraph, and answer the essential question there (Google). Expect to rewrite it more than any other paragraph.

- **Put the reader in a situation they recognize.** Start concrete, never with a definition. "A $400 bill hit your email for a static website that served two hundred visitors" beats "Amazon S3 is an object storage service."
- **Tutorial:** show the finished behavior and name what the reader needs to start.
- **Investigation or study:** name the surprise and why anyone cared.
- **It's fine to give away the finding early.** The interesting part is usually the observation that convinced you, not the conclusion itself.
- **Anchor to something they know** when it helps: "This works like X, except…"

### Headings

Headings should let a skimmer follow the whole story. Each one should name the action, observation, or decision in its section.

- Weak: *Introduction / Background / Setup / Implementation / Results / Conclusion*
- Strong: *The $400 bill / Why CloudFront kept serving stale files / Tracing a single request / What I'd do differently*
- For procedural sections, keep heading phrasing parallel: "Create a profile", "Add an account".

**Skeleton test:** read only the title and headings in order. If a heading could sit above almost any engineering post, rewrite it.

### Open each section with a reason to care

The same rule applies inside sections. Lead with why the reader should care, then give the fact.
- Fact first: "Security groups are stateful firewalls attached at the instance level."
- Reason first: "This is the first thing to check when an instance is running but still refuses connections."

---

## Step 5: Draft the body around evidence

### 5a. Match each claim to its evidence

Give each major claim something the reader can inspect, then interpret it. A trace does more work when the caption points at the idle gap. A diff does more work when the next sentence explains why those lines change the behavior.

| If you claim… | Show the reader… |
| --- | --- |
| A procedure works | The command, the relevant output, and a final check that works from the reader's stated starting point. Explain every placeholder, and any permissions or versions that affect the result. |
| A mechanism explains the behavior | One input traced through the mechanism, then a changed input whose outcome the reader can predict. |
| A change fixed a bug | A case that triggers the failure before the fix, the relevant change, and the outcome when you replay the same case. |
| A change improved performance | Baseline and new **absolute** values with units, the workload and hardware, and exactly what changed between runs. Include variance when it could affect the decision. |
| A design is a good fit | The competing option, the constraint that decided the choice, and a condition under which you'd revisit it. |
| Something is important | Proof: what breaks without it. (Not "header files are crucial," but a program that fails to compile without the header.) |

**Make sure the evidence answers the right question.** In the queue example, two log lines saying "success" prove nothing about duplicates. Deliver the same job twice and count the stored rows for that job ID. One row is evidence about the stored result. It still leaves open whether the worker *executed* twice. Spelling out exactly what your evidence proves, and what it leaves open, is what makes an engineering post worth reading.

### 5b. Show, don't tell

- Replace adjectives with numbers: not "really fast" but "p99 latency fell from 840 ms to 62 ms."
- Paste real output, including messy stack traces and exact error strings. Readers search for them.
- Show the diff (the four lines you changed), not a summary of it.
- If something is hard, show the hard part. If it's simple, show how short it is.
- Explain *why* as well as *what*. A feature list without reasons persuades nobody, and a weak "why" is much better than none.

### 5c. Build examples from real code (Julia Evans)

- **Start from real code you wrote, then strip out irrelevant details** until a self-contained example remains. Don't invent examples from nothing.
- **Make examples realistic and idiomatic.** Squaring numbers with `map` and `lambda` is code nobody writes. Sorting events by a timestamp is a task the reader has actually done. Realistic examples "sell" the concept. Contrived ones make the reader ask why the task exists.
- To find realistic cases, grep your own codebase for real uses of the thing you're explaining.
- Distilling can take hours (Evans once spent 2 hours turning hundreds of lines into 5). It's worth it, because every reader saves that time.
- Know which kind of example you're writing: a **copy-paste starting point**, or a **surprising example** that changes the reader's mental model.

### 5d. Write procedures the reader can actually run

These rules apply to tutorials, and to any step-by-step section in another post type:

- **Use a numbered list, one action per step.** You can combine two tiny actions only if they happen in the same place.
- **Say where the reader is before the action:** the directory, the console page, the file. Lead with the location, then the imperative verb: "In `config.yaml`, set `retries` to `3`."
- **Put the condition before the instruction:** "If you use zsh, add…"
- **Explain each command:** what it does and why it's needed, not just the command itself.
- **Everything must run exactly as written.** Don't abbreviate snippets with `# ... rest of code` comments. Mark every placeholder clearly (e.g., `<your-bucket-name>`) and say what to replace it with.
- **Show the expected output after each meaningful step** as a checkpoint.
- **Name the failures you hit and what they mean.** For example, `AccessDenied` here means the role is missing `s3:PutObject`.
- **Include the step that finishes the procedure** (saving, applying, restarting).
- For short UI paths, use `Select **Accounts** > **Other accounts** > **Add an account**.` Bold the UI labels but not the `>`. Screen readers may run the path together, so spell out long paths step by step.
- **Avoid "simply", "just", and "easy".** If the reader is stuck, those words tell them they're the problem.
- **Tutorial structure (DigitalOcean):** title naming the goal and platform → introduction (what you'll build and why) → prerequisites (specific, with versions) → `Step N — <verb phrase>` sections, each ending in a checkpoint → conclusion with what was accomplished and where to go next.

### 5e. Choose visuals deliberately

- **Choose the format that fits the content:**
  - a diagram for relationships (draw one for anything with more than two moving parts)
  - a trace or timeline for timing
  - a table for exact comparisons
  - selectable text for code, commands, and errors
- **Never screenshot code or error messages.** Readers need to copy and search them.
- **Write the caption first, then draw the picture that best supports it.** The caption states the takeaway, the one sentence you want remembered. If that sentence is "the GPU sits idle between launches," you know which part of the trace to crop and annotate.
- **Limit each figure to about one paragraph's worth of information.** If explaining it needs more than ~5 bullet points, split it. For complex systems, show the big picture first, then one figure per subsystem.
- **Direct attention:** box the field, add an arrow, highlight the one row that matters. Callouts on the image beat a paragraph of description.
- **Write alt text that conveys the figure's point,** not just what kind of image it is ("trace" is useless; "CPU launches leave the GPU idle 60% of the time" is useful).
- **Keep color purposeful and high contrast** so color-blind and low-vision readers can read it. Don't use bidirectional arrows when the direction matters, and label return paths.
- **Keep the tone consistent.** Playful cartoons on a dry reference post send mixed signals.
- **If you make only one visual,** make it a diagram of your scenario. A 15–30 second GIF or video is excellent for showing something running.
- Export diagrams as SVG so they scale.

---

## Step 6: Edit in three passes

Let the draft rest for at least an hour first. Then do three separate passes. Fixing everything in one pass misses things.

### Pass 1: Reasoning (does the argument hold?)

- Mark every point where you move from **observation** to **interpretation**. Is the observation actually shown?
- Put prerequisites **before** the step that needs them.
- Keep a failed attempt only if it rules out a plausible explanation. Otherwise cut it.
- Check every section against the scope from Step 2. Delete what doesn't serve it.
- Check whether you **state what the evidence leaves open**, as well as what it proves.

Then check the draft against the **13 patterns of confusing explanations** (Julia Evans):

| # | Pattern | Fix |
| --- | --- | --- |
| 1 | **Outdated assumptions** about what readers know (e.g., explaining Git by comparison to SVN) | Test the post on people who don't already know the topic. Experts share the same blind spots. |
| 2 | **Inconsistent assumptions** about the reader (explains for-loops, then assumes `malloc`) | Write for one specific person. |
| 3 | **Strained analogies** that stretch across many details | Keep each analogy to a single idea, or use implicit metaphor ("flows from producer to consumer"). |
| 4 | **Fun illustrations on dry content** | Make the design match the tone of the explanation. |
| 5 | **Unrealistic examples** | Use a realistic task drawn from real code. |
| 6 | **Jargon that means nothing to the reader** ("cryptographically secure") | Cut it, or say concretely what it means here. |
| 7 | **Missing key information** (e.g., "content-addressable" without saying the key is a hash of the content) | Ask a subject expert what core idea is missing. |
| 8 | **Too many new concepts at once** | Give each concept room. Introduce one at a time, each with a concrete artifact. |
| 9 | **Starting abstract** (a textbook definition first) | Start concrete: "Ever used `kill`? You've used signals." |
| 10 | **Unsupported statements** | Prove them by showing what breaks without the thing. |
| 11 | **No examples** | Add a simple example the reader already recognizes. |
| 12 | **Explaining the wrong way without saying it's wrong** | Say up front that it's a mistake. Frame it as an experiment, a common misconception, or a mistake you made. |
| 13 | **"What" without "why"** | Give your reasons for using the thing. A weak why beats no why. |

### Pass 2: Language (is each sentence clear?)

- **Name the actor and the action.** Use active voice. "The worker commits the row before it acknowledges the job" makes the order visible. "The row is committed prior to acknowledgment" hides it.
- **One idea per sentence.** Split sentences that branch off into subordinate clauses (which, because, unless, since…) when the clause starts a new idea.
- **Turn embedded lists into real lists.** If a sentence strings items together with "or", or lists tasks, use bullets. Use a numbered list when order matters.
- **Cut extra words:**

  | Instead of | Write |
  | --- | --- |
  | causes the triggering of | triggers |
  | provides a detailed description of | describes |
  | at this point in time | now |
  | determine the location of | find |
  | is able to | can |
  | in order to | to |
  | be that as it may | however |

- **Define an unfamiliar term where it first matters.** Then use **one name per component** consistently. Don't alternate "worker", "consumer", and "processor".
- **Prefer simple words over rare ones.** Avoid idioms and culture-specific references ("sticky wicket", baseball metaphors), because international readers and translation tools stumble on them.
- **Spell out team-internal abbreviations.** The wider the audience, the more you have to explain.
- **Voice convention (keep it consistent):**
  - Use **"you"** for anything the reader does: "Run the migration."
  - Use **"I" or "we"** only to narrate what you actually did: "We first suspected the cache."
  - Never use "we" to mean "you": not "Now we click Save."
- **Put code-related text in `code font`:** commands, file names, flags, identifiers.
- **That vs. which (US):** "that" with no comma for essential clauses; ", which" for nonessential ones.

### Pass 3: Mechanics (does it look right?)

Change the context so you see the draft fresh:
- **Read it aloud,** or use a screen reader. This exposes missing subjects, sentences that run too long, and stacked qualifications.
- **Change the font or print it.** A new view surfaces errors you've learned to skip over.
- **Re-check the skeleton test** (title and headings alone), every code block, every number, and every link.
- **Check that numbers agree everywhere.** A figure in the conclusion must match the body. The *GPT, Fast* post says 244.7 tok/s in the body and 241 in the conclusion, which is exactly the slip to catch here.

---

## Step 7: Test with a reviewer and land the ending

### Give your reviewer a task, not "thoughts?"

| Post type | Reviewer task |
| --- | --- |
| Tutorial | Run the instructions in a **fresh environment** using only the stated prerequisites. Note every point where they got stuck or had to guess. |
| Explainer | Predict the outcome of the second case, and point to the **first sentence where they had to guess**. |
| Design decision / performance study | Say **which detail they'd need** before applying the recommendation to their own system. |
| Investigation | Say which observation **convinced them** of the cause, and whether it convinced them for the right reason. |

A good reviewer doesn't need to be a subject expert to catch clarity problems. You need an expert only for pattern #7 (missing key information). Ask for specific, constructive comments. Expect 1–2 rounds.

If you can't get a reviewer, review it yourself as a persona. Write down the persona's role, goal, and what they know (e.g., "QA tester, goal: restore the database, knows SQL but not our backup tool"). Then read the draft as that person. Use more than one persona.

### Land the ending

Go back to the opening question and answer it with something the reader can act on, plus the conditions under which it holds:

- **Tutorial:** an end-to-end check that proves it works, plus where to go next.
- **Explainer:** the second case, which the reader can now predict.
- **Debugging post:** the first log field, metric, or test to check next time.
- **Design post:** the workload or constraint change that would make you switch approaches.
- **Performance study:** the conditions under which the result holds, and where it stops holding.

Don't end with "In conclusion, X is a powerful tool."

**Final test:** "Is this worth a busy engineer's time to read?"

---

## Step 8: Publish and share

- Check formatting in a rendered preview, including code blocks, tables, image sizes, and alt text.
- Use AI tools for research, outlining, line edits, and finding weak spots, but write the post yourself. Readers notice generated prose and trust the post less.
- Share it where your reader actually spends time: your team, relevant communities, social media. Don't spam and don't ask for upvotes.
- If you write often, keep TILs in one place and publish them as a collection.
- You don't need anyone's permission to write.

---

## Appendix A: Final checklist

**Brief**
- [ ] One-sentence brief: reader + what they already know → testable outcome
- [ ] Scope and non-scope written down
- [ ] Prerequisites specific, with versions, access, time, and cost

**Shape and skeleton**
- [ ] Post type chosen, and the outline follows the reader's question
- [ ] Contains stakes, a wrong turn (if instructive), and an arc
- [ ] Title names the question, outcome, or finding
- [ ] Opening is concrete and answers the essential question
- [ ] Title and headings alone tell the story
- [ ] Each section opens with a reason to care

**Evidence**
- [ ] Every major claim has inspectable evidence, interpreted in the text
- [ ] Evidence answers the right question, and open questions are stated
- [ ] Numbers are absolute, with units, workload, hardware, and variance where relevant
- [ ] Examples come from real code and are idiomatic
- [ ] Procedures: one action per step, location first, expected output, runs exactly as written, placeholders explained
- [ ] No code screenshots. Every figure has a caption stating its takeaway and alt text conveying its point

**Editing**
- [ ] Reasoning pass, including the 13 confusion patterns
- [ ] Language pass: active voice, one idea per sentence, consistent names, "you" vs. "I/we"
- [ ] Mechanics pass: read aloud, links and code checked, numbers consistent

**Test and ending**
- [ ] A reviewer completed a concrete task
- [ ] The ending returns to the opening question with an action, diagnostic, or decision rule, plus the conditions where it holds

---

## Sources

All the advice above is written out in this guide. These links are for attribution and further reading only.

- Ifeanyi Otuonye, *How to Write Compelling Technical Blogs*, AWS Builder Center: https://builder.aws.com/content/3LKQ6wBD6IxjcnWmr4NZEL0MZFx/how-to-write-compelling-technical-blogs
- PostHog Handbook, *Writing blogs as an engineer*: https://posthog.com/handbook/engineering/writing-blogs
- Google Technical Writing: [Audience](https://developers.google.com/tech-writing/one/audience) · [Documents](https://developers.google.com/tech-writing/one/documents) · [Short sentences](https://developers.google.com/tech-writing/one/short-sentences) · [Self-editing](https://developers.google.com/tech-writing/two/editing) · [Illustrations](https://developers.google.com/tech-writing/two/illustrations)
- Julia Evans: [Patterns in confusing explanations](https://jvns.ca/blog/confusing-explanations/) · [Write good examples by starting with real code](https://jvns.ca/blog/2021/07/08/writing-great-examples/)
- Simon Willison, *What to blog about*: https://simonwillison.net/2022/Nov/6/what-to-blog-about/
- DigitalOcean, *Technical Writing Guidelines*: https://www.digitalocean.com/community/tutorials/digitalocean-s-technical-writing-guidelines
- Microsoft Style Guide, *Writing step-by-step instructions*: https://learn.microsoft.com/en-us/style-guide/procedures-instructions/writing-step-by-step-instructions
- Piotr Sarna & Cynthia Dunlop, *Writing for Developers* (Manning): https://www.manning.com/books/writing-for-developers
- PyTorch team, *Accelerating Generative AI with PyTorch II: GPT, Fast*: https://pytorch.org/blog/accelerating-generative-ai-2/

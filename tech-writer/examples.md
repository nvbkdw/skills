# Worked Examples

Two examples that apply [guide.md](guide.md) end to end. The first is a hypothetical post written from scratch. The second is an analysis of a real published post: what to borrow from it and what to avoid.

---

## Example 1: The duplicate-write post (debugging investigation)

### Brief (Step 2)

> For a backend engineer who already understands queue retries, show how a worker can write the same result twice and how to verify that a fix leaves one stored result.

- **Reader:** backend engineer, uses a message queue day to day, knows at-least-once delivery in principle.
- **Non-scope:** queue fundamentals, choosing a queue product, exactly-once delivery theory.
- **Shape:** debugging investigation (symptom → causes → distinguishing test → fix → verification).

### Skeleton (Step 4): generic vs. useful

| Part | Generic draft | Useful draft |
| --- | --- | --- |
| Title | Understanding message queues | Why one retried job wrote two results |
| Opening | "Message queues are widely used in distributed systems." | "The queue showed one job ID. The results table held two rows. A worker had committed its output, then crashed before acknowledging the message. We can reproduce the duplicate by stopping it at that exact point." |
| Headings | Background / Implementation / Results | Where the second row came from / Replaying the crash after the commit / Making the result write safe to retry / Checking the row count after redelivery |

The useful opening is concrete and gives away the cause in the first paragraph. It also promises a reproduction, which is the observation that will convince the reader.

### Evidence (Step 5)

- **Wrong evidence:** two log lines saying `success`. They don't answer whether a duplicate was stored.
- **Right evidence:** deliver the same job twice and count stored rows for that job ID:
  ```sql
  SELECT count(*) FROM results WHERE job_id = 'job-42';
  -- before fix: 2    after fix: 1
  ```
- **State what the evidence leaves open:** one row proves the *stored result* is idempotent. It does **not** prove the worker executed only once. If the job has side effects (sending an email, charging a card), they need their own idempotency key.

### Ending (Step 7)

> If you see duplicate results with a single job ID, check whether your worker commits before it acknowledges. Replay a crash between those two operations. If the row count goes above one, make the write idempotent: use an upsert keyed on `job_id`, or commit the result and the acknowledgment in the same transaction. This holds for any at-least-once queue. It doesn't cover side effects outside your database.

This ending gives a diagnostic, a fix, and the conditions where they hold.

---

## Example 2: *GPT, Fast* (performance study, published by the PyTorch team)

The post asks: **how fast can transformer inference run using only native PyTorch?** Read it as a model performance investigation.

### What it does well

**States conditions up front.** Right after the intro: latency focus (batch size 1); unless otherwise specified, an A100-80GB power-limited to 330 W. The reader can immediately judge whether the results apply to their setup.

**Puts the result in every heading.** The headings carry the numbers, so the skeleton alone tells the story:

1. Starting Point (25.5 tok/s)
2. Step 1: Reducing CPU overhead through torch.compile and a static kv-cache (107.0 tok/s)
3. Sidenote: How is torch.compile helping?
4. Step 2: Alleviating memory bandwidth bottleneck through int8 weight-only quantization (157.4 tok/s)
5. Step 3: Reframing the problem using speculative decoding
6. Step 4: Reducing the size of the weights even more with int4 quantization and GPTQ (202.1 tok/s)
7. Step 5: Combining everything together (244.7 tok/s)
8. Step 6: Using Tensor Parallelism
9. Conclusion

**Every experiment has a reason to appear where it does.** This is the main move to borrow. Each transition names the bottleneck the previous measurement revealed:

| From → to | Motivating evidence or reasoning |
| --- | --- |
| Baseline → compile + static KV cache | A profiler trace shows the GPU waiting on the CPU: "heavily CPU overhead bound." The fix is to send more work to the GPU at once. |
| Compile → int8 quantization | They measure memory-bandwidth utilization (how close they are to the theoretical peak). The decoder is bandwidth-bound, so they shrink the bytes per parameter. |
| int8 → speculative decoding | "To generate 100 tokens, we must load our weights 100 times." The problem is reframed rather than micro-optimized. |
| int8 → int4 + GPTQ | If 16→8 bits helped, 4 bits should help more. Accuracy becomes the new concern, so they add GPTQ. |
| Single GPU → tensor parallelism | Everything so far was limited to one GPU. |

**Attributes results honestly.** 107.0 tok/s is attributed to compilation *together with* the static KV cache, so the comparison supports a claim only about that combination.

**Uses a counterexample.** The uncompiled int8 path was *slower* than FP16. That explains why the execution path matters when you interpret a quantization result.

**Calibrates its caveats.** int8 shows "no perceptible accuracy degradation." int4 does degrade it, "from our preliminary evals." Speculative-decoding gains vary with the text: about 2× on code and about 1.3× on general text. The post reports the range instead of the best case.

**Ends with something to act on.** The code is ~766 lines in a repo meant to be copied and forked, not installed as a library.

### What not to copy

These map directly to checks in the guide:

- **Code shown as screenshots.** Readers can't copy or search it. Use selectable text instead (Step 5e).
- **No figure captions, and one-word alt text** ("trace", "chart"). The prose does the interpreting, but a skimmer looking at a figure gets nothing. Write takeaway captions and alt text that conveys the point (Step 5e).
- **Numbers that disagree.** The body reports 244.7 tok/s (combined) and 55 tok/s (70B with tensor parallelism). The conclusion says 241 and 80. Check numbers for consistency in the mechanics pass (Step 6, Pass 3).
- **Relative-only results for speculative decoding** (no absolute tok/s). Report absolute values with units alongside the ratios (Step 5a).

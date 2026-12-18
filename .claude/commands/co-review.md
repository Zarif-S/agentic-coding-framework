# Co-Review

Review a change with the user, who leads. The agent prepares the review material, and the user forms their own view first. Then the two go through it together, and the agent raises anything the user missed. This keeps the human reviewing, not just approving. `/code-review` has an agent hunt for bugs alone; `/polish` is a readability pass. This command is neither. Run it after `/polish` and its commit, so the user reviews the readable version of the code.

Argument (optional): the files, commit or commit range to review. Default: uncommitted changes; if there are none, `HEAD`.

## Steps

1. **Get the change** — Collect the diff (`git diff HEAD` for uncommitted changes, `git show <commit>` for a commit), and read every untracked file in full. Read the root `CLAUDE.md`: its must-not-break rules ("The system" section, or a module `CLAUDE.md`) and Conventions are what the change is judged against. If nothing has changed, say so and stop.

2. **Prepare, but don't show yet** — Work out three things, and keep them back until step 4:
   - **Pseudocode** of what the change does, at the level of the method rather than the syntax. One line per step, using the project's glossary terms if it has one.
   - **Behavioural checks**: start from the checks paired with the must-not-break rules in `CLAUDE.md`, then any other tests, the main script and logged diagnostics. Run them and save their output. A rule the change touches with no paired check is listed as not covered, and you propose one. (Pairing rules with checks is under review: ADR-015.)
   - **Risk list**: the lines that could cause a failure, sorted into three tiers by risk and impact, not by count. Every line on the list names the failure it could cause and what that failure would affect; a line you can't name a failure for doesn't belong.
     - **High**: a silent failure (the code still runs, and the result is wrong) with a large impact. Start from the must-not-break rules, then add any line that reshapes, masks, detaches, indexes or broadcasts.
     - **Medium**: a failure that is silent but small, or large but would show up loudly (a crash, an obviously wrong plot).
     - **Low**: a failure the existing checks, tests or linter would catch, or one with little impact. Name what catches it.

     Order each tier by impact, worst first. If the high tier is too long to review in one sitting, the change is too big to review at once: say so and suggest splitting it, rather than cutting the list.

   Also note your own concerns, but don't share them yet.

3. **The user's read first** — Ask the user, in one message, what they expect this change to do and what they would check. Wait for their answer. If they say they have no expectation, go on, and note that in the summary.

4. **Walk through together**, in this order:
   - **Pseudocode**: show it next to their expectation. Point out where the two differ; a difference is either a gap in their model or a bug in the code, and you work out which together.
   - **Checks**: show what ran and the output, and what isn't covered by any check.
   - **Risk list**, with attention scaled to the tier:
     - **High**: show each with its file and line, the failure it could cause and its impact. For each one, ask a "what if" question (for example "what happens if this mask is taken from the next step instead of this one?") before giving your reading.
     - **Medium**: show each with a one-line note on why it matters, for the user to skim. No questions unless they ask.
     - **Low**: one line each, grouped, saying what already catches the failure.

5. **Your remaining concerns** — Only now raise the concerns the user didn't. For each, give the file and line and a concrete failure: an input or state that produces a wrong result.

6. **Decide** — The user approves, or asks for changes. Don't edit anything during the review. If they ask for changes, list them and fix them after the review ends, in their own commit. Fixes at this stage are refinements, so don't rerun `/check-done` or `/polish`: rerun the behavioural checks, and show the user the fix's diff with a one-line summary per change. If a fix turns out not to be small (it changes the pseudocode), say so; that needs a fresh `/co-review`.

7. **Record** — If the review found a bug that had reached the code, add an entry to `LESSONS_LEARNED.md`. Add its check to the list of behavioural checks, so the same bug can't get through again. If the project has a `/teach` workspace and the user's expectation missed something, mention that a learning record may be worth writing.

---

## Summary Format

```
## Co-Review: [scope], [date]

**Outcome**: approved | changes requested

**User's read vs the code**: [where they matched; where they differed and what that turned out to be]

**Checks**: [ran: name → result] · [not covered: rule]

**Risk list reviewed**: High: [file:line → failure] · Medium: [file:line → failure] · Low: [count, and what catches them]

**Raised by the agent**: [concern → file:line] or none

**Follow-ups**: [changes to make, checks to add, lessons to record]
```

---

## Rules

- Never show the pseudocode, the risk list or your concerns before the user has given their read (step 3). Seeing yours first turns their review into agreeing with you.
- Don't ask the user to read the whole diff. The pseudocode and the risk list are the review.
- The tier sets how much attention a line gets, not whether it appears. Don't drop medium or low lines to shorten the review.
- Every concern needs a concrete failure. "This could be clearer" belongs in `/polish`, not here.
- Report check results only from output you ran. A check you proposed but didn't run is listed as not covered.
- Don't edit code during the review.

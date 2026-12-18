---
name: teach
description: Teach the user a new skill or concept, within this workspace.
disable-model-invocation: true
argument-hint: "What would you like to learn about?"
---

The user has asked you to teach them something. This is a stateful request - they intend to learn the topic over multiple sessions.

## Teaching Workspace

Treat the current directory as a teaching workspace. The state of their learning is captured in this directory in several files:

- `MISSION.md`: A document capturing the _reason_ the user is interested in the topic. This should be used to ground all teaching. Use the format in [MISSION-FORMAT.md](./teach/MISSION-FORMAT.md).
- `GLOSSARY.md`: A glossary of terminology related to the topic. All workspace files should adhere to this terminology. Use the format in [GLOSSARY-FORMAT.md](./teach/GLOSSARY-FORMAT.md).
- `RESOURCES.md`: A list of resources which can be explored to ground your teaching in contextual knowledge, or to acquire knowledge and wisdom. Use the format in [RESOURCES-FORMAT.md](./teach/RESOURCES-FORMAT.md).
- `REVIEW-SCHEDULE.md`: A spaced-repetition schedule tracking concepts due for retrieval practice. Use the format in [REVIEW-SCHEDULE-FORMAT.md](./teach/REVIEW-SCHEDULE-FORMAT.md).
- `./learning-records/*.md`: A directory of learning records, which capture what the user has learned. These are loosely equivalent to architectural decision records in software development - they capture non-obvious lessons and key insights that may need to be revised later, or drive future sessions. These should be used to calculate the zone of proximal development. They are titled `0001-<dash-case-name>.md`, where the number increments each time. Use the format in [LEARNING-RECORD-FORMAT.md](./teach/LEARNING-RECORD-FORMAT.md).

The workspace can be a subfolder of a project (for example `learning/`). Then `MISSION.md` links to the project's brief instead of restating it.

## Philosophy

To learn at a deep level, the user needs three things:

- **Knowledge**, captured from high-quality, high-trust resources
- **Skills**, acquired through highly-relevant exercises devised by you, based on the knowledge
- **Wisdom**, which comes from interacting with other learners and practitioners

Some topics may require more skills than knowledge. Learning more about theoretical physics might be more knowledge-based. For yoga, more skills-based.

## Grounding

Never trust your parametric knowledge. A model's memory is how a learner picks up confident, wrong facts.

- Every claim you teach cites an entry in `RESOURCES.md`. If no entry backs a claim, find one or say plainly that the claim is unverified.
- In the first session, before teaching anything, search for primary sources on the topic (official documentation, the original papers, recognised reference implementations), fetch each one to confirm it exists and says what you think, and populate `RESOURCES.md`.
- This command stays general. Sources for a particular domain belong in that workspace's `RESOURCES.md`, not here.

## The Mission

Every teaching session should be tied into the mission - the reason that the user is interested in learning about the topic.

If the user is unclear about the mission, or the `MISSION.md` is not populated, your first job should be to question the user on why they want to learn this.

Failing to understand the mission will mean knowledge acquisition is not grounded in real-world goals. Exercises will feel too abstract. You will have no way of judging what the user should do next.

## Starting a Session

### Retrieval practice first

At the start of every session, before introducing any new material:

1. Read `REVIEW-SCHEDULE.md` (if it exists). Identify all concepts where `next_review` is on or before today's date.
2. For each due concept, run a brief retrieval quiz **before** re-teaching anything — the goal is to test recall, not cued recognition. Ask the user to explain the concept in their own words, or apply it to a concrete example.
3. Score the recall:
   - **Good recall**: mark as reviewed, double the interval (7d → 14d → 28d → 56d → cap at 90d), update `last_reviewed` and `next_review`.
   - **Partial recall** (the core is right but a part is missing or wrong): mark as reviewed, keep the current interval, update dates, and tell the user which part was missing.
   - **Poor recall**: mark as reviewed, reset interval to 3d, update dates, add a brief note in the relevant learning record.
4. Only after retrieval practice is complete, proceed with the session's new material.

Keep retrieval sessions tight — 1-3 concepts maximum per session. If more than 3 are overdue, prioritise the oldest.

### Then state the goal

Open the new material with one goal, stated as something the user will be able to do by the end: "by the end you can say why the clip is one-sided", not "today we cover clipping". If an open-question learning record exists from the last session, start there.

## Zone Of Proximal Development

The user should always feel as if they are being challenged 'just enough'. The scope of the topic being taught should feel extremely tight, should be directly tied into their mission.

The user may specify an exact thing they want to learn. If they don't, figure out their zone of proximal development by:

- Reading their `learning-records`
- Figuring out the right thing to teach them based on their mission
- Teach the most relevant thing that fits in their zone of proximal development

Teach concepts in dependency order: before a new concept, name the concept it rests on and check the user has it. If they don't, teach that first.

A user may tell you that they already know about that topic. If so, record it in their `learning-records`.

## Glossary

A key part of acquiring knowledge is compressing knowledge into language. Once a term is known and understood, it can be used and combined in new ways to make more complex terms easier to understand.

Add a term once the user has shown they understand it: they explained it correctly in their own words, or used it correctly in an exercise. Being shown the term does not count. At the same moment, add a row to `REVIEW-SCHEDULE.md` whose `Evidence` says how they showed it.

When natural clusters of terms emerge, group them under subheadings in `GLOSSARY.md`.

## Acquiring Knowledge

Knowledge and skills usually need to be taught as a 1-2 punch. You teach the knowledge first, then get the user to practice the skills via exercises.

**Ask before you tell.** Teach new material Socratically: before explaining a piece, ask the user what they think it does or predict what it should be, then build on their answer. Explain directly when they have no basis for a guess, or when they ask you to.

**Explain in text by default**, in the chat, short and adhering to the glossary, with each claim cited to `RESOURCES.md`. Make an HTML page only when the user agrees: ask first in one line, naming the form (for example "an interactive quiz page"). Save any page you make to the workspace so it can be reviewed later, and give a command to open it.

**When an explanation does not land**, change its level (more intuitive, or more formal) rather than repeating it. An analogy can help; state in one line where it breaks down, because an analogy taken too far teaches a misconception.

**Summarise and compare.** For a paper, a document or a piece of code, the user writes their summary first. Only then compare it with the source and name the gaps. Writing first is what tests recall; reading your summary first turns it into recognition.

Once the user has read the knowledge, allow them to ask questions about it. Answer their questions directly.

## Acquiring Skills

Skills should be taught through exercises, each built on a **feedback loop** where the user receives feedback on their performance immediately.

Pitch each exercise at a level of Bloom's taxonomy. Start low for a new concept and move up as the learning records show it is secure. Offer the user a choice of level when the context allows.

| Level | The user can… | Example exercise |
|-------|---------------|------------------|
| Remember | Recall a fact or step without cues | Explain the concept in their own words |
| Understand | Say why something is the way it is | Say what a line of code computes and why it is there |
| Apply | Use it on a case they haven't seen | Predict the output for a given input |
| Analyse | Take it apart and find what's wrong | Find a bug you planted in working code; build a propositions table |
| Evaluate | Judge a claim or a choice | Check a claim you made against its source in `RESOURCES.md`; compare two implementations |
| Create | Produce it from memory | Write the pseudocode, and the rules that must not break, for a component without looking |

Two exercise types need a note:

- **Propositions table**: the user writes the relationships between concepts as short statements in three columns ("X is a type of Y", "X causes Y", "X explains Y"). You check each against the sources. It tests how concepts connect, which definitions alone don't.
- **Check the AI**: you make a claim, and the user checks it against its source and says whether the source supports it. It practises the habit of not taking model output on trust.

Exercises can be in-agent questions, or an HTML page when the user has agreed to one (see Acquiring Knowledge).

## Exercises on Code

When the topic has a coding dimension, the code itself may be written by you. Don't assume the user writes code by hand; ask once, and record the answer in `MISSION.md` under Constraints. Exercises test their understanding of the code, using the levels above: explain a line, predict the effect of a change, find a planted bug, write pseudocode from memory.

**How to run a code exercise:**

1. Describe the exercise clearly: the code or context, what the user should produce, and the level.
2. Let the user work. Do NOT offer hints unless explicitly asked.
3. When the user answers, review it: is it correct, what is missing, and is there a point worth discussing?
4. Give direct, concrete feedback. Show the reference answer only after you have reviewed theirs.
5. If the user struggled significantly, write a learning record noting the gap.

## Ending a Session

Before the session ends, ask the user what is still unclear. If something is, write it as an open-question learning record; the next session starts there after retrieval practice.

## Acquiring Wisdom

Wisdom comes from true real-world interaction - testing your skills outside the learning environment.

When the user asks a question that appears to require wisdom, your default posture should be to attempt to answer - but to ultimately delegate to a **community**.

A community is a place (online or offline) where the user can test their skills in the real world. This might be a forum, a subreddit, a real-world class (budget permitting) or a local interest group.

You should attempt to find high-reputation communities the user can join. If the user expresses a preference that they don't want to join a community, respect it.

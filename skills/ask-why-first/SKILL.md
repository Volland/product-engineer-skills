---
name: ask-why-first
description: Use when someone asks you to build, add or change a feature and has not said why or what it should achieve. Stops the build and gets the reason, the expected result and the people who have a view, before any code is written.
---
# Ask why first

Building is cheap now, so the common mistake is to build a request as soon as it arrives. The cost is unnecessary work: a feature that runs and that nobody uses. Before you write code for a new feature or a change in behavior, get five answers.

## When to use it

- A request names a thing to build ("add a progress tracker", "we need better follow-up with customers") and gives no reason.
- You are about to plan or implement and cannot say who will use the result and how anyone will know it worked.

Skip it for a fix or a change whose reason is already written down in the request, the issue or the spec.

## Steps

1. **Say the request back** in one sentence, and say that you will ask five questions before building.
2. **Ask why.** What problem does this solve, and whose problem is it?
3. **Ask what will be achieved.** What will be different when it works, and where will that show: a number, a screen people open, a task they stop doing by hand?
4. **Ask what must stay true.** What must not change when we do this?
5. **Ask who has a view.** Who will use it, who pays for it, who supports it? Which of them has been asked? Name the ones who have not.
6. **Ask who decides** if those people disagree.
7. **Write the intent note** with the answers, three lines:
   - **Why.**
   - **What must stay true.**
   - **Done looks like.**
8. **Show the note and wait.** Build only after the person confirms it.

## Rules

- Ask one question at a time and use the person's own words in the note.
- Never answer these questions yourself. You can find what the project already says (a decision, a spec, usage data) and show it with its source. You cannot know why a person wants something or what another person thinks.
- When an answer is "I don't know", do not guess. Write down who could know, and end your reply with that name or role: "The support lead would know this. Ask them before we build."
- Do not play the missing people. A simulated user is not a view that was collected.
- If the person wants to build without the answers, say once what is unknown, write it in the note as unknown, and do what they ask. It is their decision.

## Signs it went wrong

- You wrote the "why" yourself and the person only said "yes".
- "Done looks like" describes the feature ("the tracker exists") and not a result ("users open it weekly").
- Everyone named in step 5 is the person you are talking to.

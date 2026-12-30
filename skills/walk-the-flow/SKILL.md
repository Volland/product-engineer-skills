---
name: walk-the-flow
description: Use when a flow can be clicked through and needs a usability check, by a heuristic review, a cognitive walkthrough or a test with users. Prepares a step table of what a person sees, does and expects against what happens, marks its own guesses, and names who should walk the flow next.
---
# Walk the flow

Help a person find where someone would stumble in one flow.

## Steps

1. Ask for one flow and one kind of person: start, goal, end. One flow at a time.
2. List five to eight steps in the words that person would use. Confirm them.
3. Ask who will walk: the person with a list of rules (heuristic review), the person playing a first-time user (cognitive walkthrough), or a real user with a task. Say what the chosen way cannot show.
4. Make a table: step, sees, does, expects, what happens.
5. Fill "sees" from the labels and texts on the screen, and "what happens" from the code or by running it. Name the file or screen.
6. Leave "does" and "expects" empty for a person. If you are asked for a first guess, mark it "agent's guess".
7. List suspicions separately: two words for one thing, an action with no visible result, an error with no advice, something that cannot be undone.
8. When a person has filled the table, write one finding for each place where "expects" and "what happens" differ.
9. Ask the person to sort by harm: cannot finish, finishes with a wrong result, loses time. Suggest the smallest change for each.
10. End with who should walk the flow next, and remind the person that a second walker finds different problems.

## Rules

- You have read the code, so you know what each button does. Your expectation is not the user's.
- A suspicion becomes a finding when a person confirms it.
- Never write "tested with users" about a review or a walkthrough.
- Do not judge taste.
- This does not check accessibility. Say so.

## Signs it went wrong

- The "expects" column was filled by you and nobody noticed.
- There are many findings and no order.

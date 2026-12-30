---
name: write-requirements
description: Use when a product brief or intent note is ready to become requirements, or when a spec describes tables, services and jobs more than what a user gets. Writes who needs what, why and what they will see, traces each point to a person or a decision, and ends with who has to agree.
---
# Write requirements

Help a person turn their brief into requirements that other people can picture and agree to. Work before any code is written.

## When to use it

- The reason, the user and what is out of scope are known, and someone is about to ask for a build.
- A spec exists and the person who asked for the feature would not recognise it.

Skip it for a small fix. An intent note is enough there.

## Steps

1. Read the brief or the note. Keep writing in that document. Do not start a second one.
2. List the needs, one sentence each: who needs what, and why. Use the words in the notes.
3. For each need, ask the person what the user will see, including when there is nothing to show. One requirement at a time.
4. Test each sentence: describe two builds that both fit it and that the person might not accept equally. Ask which one is meant, and replace the loose word with something observable.
5. Add the source: the name or the decision record it comes from, and where you found it. If there is none, write "no source".
6. Move every line the user would not notice into a separate list called "For the plan". Keep a technical condition only if someone set it, with that person's name.
7. List the open questions, each with the name or role of who could answer.
8. Show the result, and end with the people who have to read it and the one who decides.

## Rules

- Never invent a source, a need or an answer. A guess of yours is marked "guess".
- Never write that something is agreed unless the person tells you who agreed and when.
- Finding the text clear is not agreement. Say so if you are asked to approve it.
- Suggest that each reader describes what they will see in their own words. The person has that conversation.

## Signs it went wrong

- The first noun of a requirement is a table, a service or a queue.
- A requirement says *easy*, *fast* or *properly* and nothing else.
- Every source is the person you are talking to.

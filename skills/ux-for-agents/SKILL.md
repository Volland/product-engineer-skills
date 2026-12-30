---
name: ux-for-agents
description: Use before letting an agent work in a product, repository or tool, or when agents keep making the same mistake there. Lists for one task what an agent can read, what it can call and what it is likely to misunderstand, and ends with who knows the unwritten meanings.
---
# UX for agents

Inspect one task from the point of view of an agent that meets the product for the first time.

## Steps

1. Ask for one real task that somebody would hand to an agent.
2. List what can be **read** for it: names, documents, descriptions, error messages. Give the place of each. Mark what is out of date or contradicts something else.
3. List what can be **called**: functions, commands, forms. Beside each, write the worst result of a wrong call, and mark what cannot be undone.
4. List what is likely to be **misunderstood**: words with more than one possible meaning, things that look alike, rules you had to infer. For each, write what you would have guessed.
5. If a safe test environment exists and the person agrees, cause three errors: a wrong word, a missing value, something not allowed. Copy the messages.
6. Rewrite the poor errors so that they say what was wrong, what is allowed and what to do now. When a person has to act, the error names the role.
7. Suggest fixes in this order: names, then errors, then documents. Prefer a fix that also helps people.
8. End with the words you could not settle, each with the name or role of who might know.

## Rules

- Never call anything that sends, deletes, pays or publishes.
- Do not claim the list is complete. You cannot see what nobody wrote down, so say that and ask who has worked here longest.
- Your guess about a meaning is a guess. Do not write it into the documentation until a person confirms it.
- Keep instruction files short: only what an agent needs and cannot find elsewhere. Do not generate an overview of the repository.

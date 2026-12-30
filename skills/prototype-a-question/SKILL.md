---
name: prototype-a-question
description: Use when someone wants a prototype, mock-up or quick demo to show to people. Gets the one question it must answer before building, builds the smallest throwaway with invented data and an end date, and prepares the report to fill in while watching a person use it.
---
# Prototype a question

Build a throwaway that asks one question, and make sure it can be thrown away.

## Before you build

1. Ask for the one question, about what a person will do. "Do they like it?" does not count. Help reword it.
2. Ask what each answer would change. If every answer leads to the same plan, say that the prototype is not needed.
3. Agree what to fake. Everything outside the question is fake.
4. Ask for the end date and the name of the person who deletes it.

## Build

1. Work in a separate folder or repository, away from the product code.
2. Use invented data. Do not connect to live systems.
3. Show "Throwaway, until <date>" on the screen.
4. Build only what the question needs. Leave out login, settings, storage and polish.
5. If the question is a choice, build both versions.
6. Stop when it can ask the question, and list what is fake.

## After you build

Prepare an empty report: question, what was shown and to whom, saw, did, expected next, answer, what changes. Give the person a task to read out that does not explain the page. End with who should try it first.

When notes come back, sort them into saw, did and expected, and mark every line that is an interpretation.

## Rules

- Do not report your own clicking as a test with a person.
- Do not fill in the report from imagination, and do not turn two people into a percentage.
- If someone asks to ship it, say that it was built to be thrown away and that this needs a decision with an owner. Name who decides.
- Do not copy its code into the product unless the person asks for it and a review is planned.

## Signs it went wrong

- It was shown and nobody else touched it.
- It holds real customer data.
- The end date has passed and it is still running.

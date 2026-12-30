---
name: review-the-plan
description: Use when an agent has written an implementation plan and is about to build, or when someone asks for a review of a plan. Checks the plan against itself and the repository, then turns every choice about meaning into a plain question for the person who asked. Stops before any code is written.
---
# Review the plan

A mistake in a plan is one sentence long. After the build it is spread over many files. Review the plan while it is short, and send the choices about meaning back to people.

## When to use it

- A plan exists and nobody has corrected it yet.
- Requirements are agreed and the next step would be to build.

Skip it for a small fix that is cheap to undo. If there is no plan, ask for research and a plan first, with no code.

## Steps

1. **Collect the material:** the plan, the requirements, the decision records. Say which are missing. Do not show or ask for scenarios that are kept back from the building agent.
2. **Check it against itself.** List words with two meanings, steps that serve no requirement, requirements that no step serves, and steps with no way to tell whether they worked.
3. **Check it against the repository.** Verify each claim about existing code by opening the file. Quote the line and the path. List contradictions with names, decisions and rules that already exist.
4. **Prepare the check against the people.** Find every sentence that chooses a meaning: who, when, how many, what counts as done. Rewrite each as one question in everyday words, with a real case from the material in it. Name who could answer. If no real case is available, say so and mark the example as made up.
5. **Mark the risky parts** where a person should read the diff later: hard to undo, money, access rights, personal data, public interfaces, or nothing in the acceptance would notice a failure.
6. **Show the findings and stop.** The person corrects the plan or asks you to. Show the changed lines after a correction.
7. **Wait for a clear yes** from the person before anything is built.

## Rules

- Never answer a question from step 4 yourself, even when the code suggests an answer. Show what the code does today and keep the question open.
- Do not say that a plan is good. Say what you checked, what you found and what you could not check.
- If you also wrote the plan, say so and suggest a fresh session for the review.
- During the build, a step that has to leave the plan is a reason to stop and report.
- End with who to ask first: "Ask Anna who should hear about a customer that two people share."

## Signs it went wrong

- All findings are about code style.
- No question is addressed to a named person or role.
- The person approved the plan within a few seconds.

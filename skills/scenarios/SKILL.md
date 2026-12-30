---
name: scenarios
description: Use when requirements are agreed and someone needs a way to accept what an agent builds without reading the code, or when all tests pass and nobody knows whether the feature is right. Helps write end-to-end stories from the user's side, runs them with evidence, and ends with who confirms them.
---
# Scenarios as acceptance

Help a person write a few stories about a user that decide whether a build is accepted. Use this in a session that is separate from the one that builds.

## Write

1. Take one requirement and the person it names.
2. Ask for a real event: "When did this last go wrong, and for whom?" Search old tickets if you are allowed to, and say where you found each case.
3. Write each story with a day, a person, what has already happened, what they do and what they see. Replace the names of real customers.
4. End each one with something that can be answered yes or no.
5. Remove every word that would change if the code were built another way.
6. Cover one normal case. For the rest, suggest days when something is missing, late or doubled. Mark each story you made up as "invented".
7. Check that the rule behind each story is in the requirements. If it is not, report the gap. A hidden story must not hold a hidden rule.
8. Ask which story goes into the document as an example. Ask where the others are kept, and remind the person that the building agent must have no access there.

## Run

1. Walk through each story in the product, as the user would.
2. For each one, report what was expected, what you saw and the evidence.
3. When they differ, name the three suspects: the build, the requirement, the scenario. Do not choose for the person.

## Rules

- Never change a story to make it pass.
- Never show the kept-back stories to a building agent, and do not quote them in a bug report.
- Say what the stories cannot show: security, private data and the state of the code.
- You report. A person accepts.
- End with the name or role of the person who should confirm that the stories are true to life. If nobody has, say so.

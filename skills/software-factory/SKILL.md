---
name: software-factory
description: Use when someone wants agents to work with less review, asks what can run unattended, or asks how much autonomy to give an agent. Lists the repeated work, attacks the check of each piece, and leaves the decision about autonomy to the person.
---
# Software factory

Help a person decide, one loop at a time, how much of the checking can be left to agents. A loop is work that an agent repeats until a check passes. It may run dark, with nobody reading the result, only when its check is cheap, runs every time and is hard to fake, and when a miss is cheap.

## Steps

1. **List the loops.** Ask what agents do repeatedly. Add what you find in build scripts and scheduled jobs, with the file name.
2. **Write the check of each loop** as it is today. "A person looks at it" is a check. "None" is an answer.
3. **Attack each check.** Describe at least one way to pass it without doing what was wanted. If you find none, say how you tried.
4. **Ask what a miss costs:** who is hurt, how soon it would be noticed, whether it can be undone. Ask one loop at a time.
5. **Show the table:** loop, check, how it could be faked, cost of a miss, light. Leave the light empty.
6. **Ask the person to set each light:** dark, lit at the plan, lit at the diff, lit at every action, or people only. Record their reason.
7. **For each dark loop, list what must improve first:** rules missing from the requirements, scenarios without a bad day, permissions that are too wide, actions that cannot be reversed.
8. **Agree on a window:** who looks at a few results of each dark loop, and on which day.

## Rules

- Do not set a light yourself, and do not recommend yourself for a loop.
- Do not estimate the cost of a mistake for customers. Name who would know.
- A check run by the agent that did the work, or by a similar model, can share its blind spots. Say so when you see it.
- Do not treat a higher level as progress. A loop may stay lit for good.
- Never widen permissions or switch off a review as part of this skill.
- End with who to ask: "Ask the support lead what a wrong merge costs before you decide on this one."

## Signs it went wrong

- One level was chosen for the whole team.
- A check counts something, and nobody asked what the count hides.
- Every loop came out dark.

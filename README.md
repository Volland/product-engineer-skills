# The Product Engineer: agent skills

Agent skills for the book *The Product Engineer: Install the Skills in Yourself Before You Hand Them to an Agent* by Volodymyr Pavlyshyn. The book is being written; this repository grows with it.

The book teaches each skill to a person first. The agent version of the skill, the one in this repository, comes last in every chapter. Install the skill in yourself, then install it here.

## Skills

First versions, written with the chapters. They have not been tried in real sessions yet.

| Skill | When to use it |
|---|---|
| `ask-why-first` | Use when someone asks you to build, add or change a feature and has not said why or what it should achieve |
| `assess-the-option` | Use when an option could be built and nobody has decided whether it is worth it or how much time it deserves |
| `build-small-and-show` | Use when a product brief is ready and the first version is about to be built, or when someone has just shown a build to a person |
| `compare-the-meanings` | Use when several people have given their view on a request and seem to agree, or use the same word |
| `context-and-memory` | Use at the end of an agent session to turn what it settled into notes a person can review, or before a session to write a context packet of about ten lines in place of an old transcript |
| `find-my-skill-gaps` | Use when someone wants to know which product skills they own, leave to others or miss, or where to start in The Product Engineer |
| `interview-one-person` | Use before or after an interview with a user or stakeholder |
| `learn-from-use` | Use when something has shipped and people have had it for a while, or when someone asks whether a feature works, what to improve next or what usage data means |
| `map-the-stakeholders` | Use before asking people about a product request, or when views on it conflict |
| `product-engineer` | Use when a request for a product or a feature is vague, when people may mean different things by it, or when the user asks to work as a product engineer |
| `prototype-a-question` | Use when someone wants a prototype, mock-up or quick demo to show to people |
| `record-the-decision` | Use after a product decision, including a decision not to build something |
| `review-the-plan` | Use when an agent has written an implementation plan and is about to build, or when someone asks for a review of a plan |
| `scenarios` | Use when requirements are agreed and someone needs a way to accept what an agent builds without reading the code, or when all tests pass and nobody knows whether the feature is right |
| `settle-the-meaning` | Use when two or more people want incompatible things from a request |
| `software-factory` | Use when someone wants agents to work with less review, asks what can run unattended, or asks how much autonomy to give an agent |
| `sort-the-request` | Use when a product request has arrived and it is unclear how much asking, analysis or testing it needs before building |
| `state-the-belief` | Use when a plan depends on how people will behave and nobody has seen them behave that way |
| `ux-for-agents` | Use before letting an agent work in a product, repository or tool, or when agents keep making the same mistake there |
| `walk-the-flow` | Use when a flow can be clicked through and needs a usability check, by a heuristic review, a cognitive walkthrough or a test with users |
| `widen-the-options` | Use when the meaning of a product request is settled and the first solution is about to become the plan |
| `write-requirements` | Use when a product brief or intent note is ready to become requirements, or when a spec describes tables, services and jobs more than what a user gets |
| `write-the-product-brief` | Use when an intent note or a clear reason exists and an agent is about to build |

## Install

As a Claude Code plugin, from a clone of this repository:

```sh
claude --plugin-dir /path/to/this/repository
```

Or copy a folder from `skills/` into `.claude/skills/` of your project, or into `~/.claude/skills/` for every project. Each skill is one `SKILL.md` file, so other agents that read skill files can use them too.

## What these skills will not do

They will not answer for the people involved. When a skill does not know why someone wants something, or what another person thinks, it says who to ask.

## License

MIT. See [LICENSE](LICENSE).

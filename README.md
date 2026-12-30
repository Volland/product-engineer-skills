# The Product Engineer: agent skills

Agent skills for the book *The Product Engineer: Install the Skills in Yourself Before You Hand Them to an Agent* by Volodymyr Pavlyshyn. The book is being written; this repository grows with it.

The book teaches each skill to a person first. The agent version of the skill, the one in this repository, comes last in every chapter. Install the skill in yourself, then install it here.

## Skills

| Skill | What it does | Status |
|---|---|---|
| `product-engineer` | The whole method: routes a request through ask why, listen, agree, write, build and check | first version |
| `ask-why-first` | Before building, gets the reason, the expected result and the people who have a view | first version |
| Listen, agree, write, build and check | One skill per chapter of the book | planned |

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

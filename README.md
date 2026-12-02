# turkce-flow

An orchestrated build flow for [Claude Code](https://claude.com/claude-code), made for developing a **Turkish-learning app**. Forked from [savvy-flow](https://github.com/johnnyvizz/claude-kit/tree/main/plugins/savvy-flow) by johnnyvizz and reshaped around one observation: in a language app, the code is rarely the hardest part - the Turkish is.

Run `/turkce-flow <task>` (`/turkce-flow:turkce-flow` when installed as a plugin). The session model acts as the **PM**: it plans, owns design and final judgment, keeps the queue, hands tasks to role-based worker subagents and adversarially reviews what they return.

## Roles

| Agent | Model / effort | For |
| --- | --- | --- |
| `turkce-teacher` | Opus / xhigh | All Turkish content: grammar steps, explanations, exercises, answer keys, marking rules, linguistic rulings |
| `turkce-planner` | Opus / high | Specs, content/data contracts, rule wording, open-question lists |
| `turkce-designer` | Opus / high | Implementing approved screens and components |
| `turkce-backend` | Opus / medium | Loaders, pipelines, storage, scoring and answer-checking logic |
| `turkce-reviewer` | Opus / high | Independent second check of Turkish content and risky code; reports, does not fix |
| `turkce-light` | Opus / low | Mechanical edits, config, running builds/tests |

**Models live in the agent files.** Each agent's `model:` / `effort:` frontmatter is the single source of truth, so the PM never has to ask you to confirm a model for a role. To try a stronger Teacher, change `model: opus` to `model: fable` in `agents/turkce-teacher.md` and watch your usage.

## What changed from savvy-flow

- **Roles instead of difficulty tiers.** savvy-flow picks Light → Fable by how hard the code is. Here work is routed by kind, and anything that could teach the learner something false goes to the Teacher, however small.
- **Writer and checker are different agents.** Turkish content is written by the Teacher and checked independently by the Reviewer before the PM accepts it; disagreements go back to the Teacher, then to you or a native speaker, and the ruling is recorded.
- **Project memory in files:** `docs/standing-orders.md` (your durable rules), `docs/curriculum.md` (learning path and linguistic rulings), `queue.md` (per-role task lists), plus savvy-flow's `CLAUDE.md`, `docs/SPEC.md` and `filemap.md`.
- **Resource rule built in.** The PM respects a "one heavy run at a time" style rule from standing orders and stops handing out new writing when untested work piles up.
- **Turkish checks built into the prompts:** vowel harmony, consonant softening, buffer letters, suffix order, İ/i and I/ı (including Turkish-aware casing in code and CSS), apostrophes on proper nouns, accepted-answer variants.

## With savvy-progress

Works alone. With johnnyvizz's [savvy-progress](https://github.com/johnnyvizz/claude-kit/tree/main/plugins/savvy-progress) mod installed, the PM drives a progress bar above the prompt and each worker reports its steps to the agents panel.

## Install

### From the marketplace

In Claude Code:

```
/plugin marketplace add cristianbupo/turkce-flow
/plugin install turkce-flow@turkce-flow
```

Restart the session. Plugin skills and agents are namespaced: `/turkce-flow:turkce-flow`, `turkce-flow:turkce-teacher` and so on.

### By hand

```bash
git clone https://github.com/cristianbupo/turkce-flow.git ~/turkce-flow
cp -R ~/turkce-flow/plugins/turkce-flow/skills/turkce-flow ~/.claude/skills/
cp ~/turkce-flow/plugins/turkce-flow/agents/*.md ~/.claude/agents/
```

Names stay short this way: `/turkce-flow`, `turkce-teacher`.

## Moving an existing multi-chat setup over

If you already run one chat per role with a PM chat on top:

1. Copy your standing rules into `docs/standing-orders.md` and **delete any model assignments** from them (the agent files decide models now).
2. Move the Teacher's rulings and the grammar step order into `docs/curriculum.md`.
3. Keep your `queue.md`; the PM reads and updates it.
4. Start with `/turkce-flow pick up the queue`.

## License

MIT. Original savvy-flow © johnnyvizz.

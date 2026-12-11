# craft

A set of Claude Code skills for making things well: a feature, a tool, a sound, a picture, a piece of writing, a research approach. Each skill is one stage of making, with a short list of common failure modes. The skill text is written in Japanese; the frontmatter descriptions (which decide when a skill loads) are in English.

## Install

```sh
git clone <this repo> craft
cp -R craft/skills/* ~/.claude/skills/
```

Each folder under `skills/` is one skill (`SKILL.md` with `name` and `description` frontmatter).

## Skills

| Skill | One line |
|---|---|
| `craft` | Entry point: the order of the stages, how to go back, how much process a job deserves. |
| `craft-benchmark` | Before making, collect real examples and prior work; read out what cues make something feel real; do not copy. |
| `craft-why-why` | When something falls short, descend five whys, split the branches, and run a cheap test to find the root before polishing. |
| `craft-swot` | Place your work among the benchmarks, find the open space, and commit to one stated bet. |
| `craft-design` | Decide one dish: walk from law to value to want to move; collect earlier decisions; avoid bare prohibitions; choose instead of listing options. |
| `craft-build` | Build for the next person to fix or extend: spine first, no patching on top of what is being replaced, rules as external tables, no workarounds around gates. |
| `craft-verify` | Judge whether the change worked: write the bet first, look at the real thing in motion and in context, treat machine scores as a sieve, measure the ceiling. |
| `craft-review` | Before presenting or accepting work: say what each part is for, read the diff for detours, lead with the hole, do not end a report as a log. |
| `craft-stuck` | When work has come back twice: stop, list the rules you are enforcing, drop means that crept in as dogma, stop burnt jobs, scatter small tries. |

## How they fit

```
benchmark -> why-why -> swot -> design -> build -> verify -> review
     ^                                        |
     +---------- stuck (any stage) -----------+
```

Stages are tools, not ceremony: a few-line fix needs only build and verify. A failed check feeds the next design; two returns at the same place open `craft-stuck`. The skills refer to each other by name, to `kitchen-brigade` (separate package) for handing work to subagents, and optionally to some `superpowers` skills if installed.

## License

MIT. See `LICENSE`. No third-party text is included.

---

## 日本語

Claude Code 用のスキル集。何かを作る仕事を、段（本物を集める、根を割る、空きを見つける、決める、作る、確かめる、出す、詰まった時）に分けて、各段の要点とよくある外れを短くまとめています。`skills/` の中身を `~/.claude/skills/` に写して使います。仕事の大きさに合わせて、使う段を減らしてください。MIT ライセンス。

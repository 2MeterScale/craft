# craft

Nine agent skills (SKILL.md, the open Agent Skills format) for making things well: a feature, a tool, a sound, a picture, a piece of writing, a research approach. Each skill is one stage of making, with a short list of common failure modes. The skill text is written in Japanese; the frontmatter descriptions (which decide when a skill loads) are in English.

## Install

Each skill is a folder with a `SKILL.md` (standard frontmatter: `name`, `description`, `license`, `compatibility`, `metadata`). Copy or symlink the folders into the skills directory of your harness. Keep the real files in one place and link to them.

Tested in Claude Code. The other tools in this table read the same format; their paths were checked against each tool's docs, not run.

| Harness | Project | User |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex CLI | `.agents/skills/` | `~/.agents/skills/` |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` |
| OpenCode, Goose | `.agents/skills/` (also `.claude/skills/`) | `~/.agents/skills/` |
| VS Code / Copilot | `.github/skills/` | `~/.copilot/skills/` |

Example: `ln -s "$PWD"/skills/* ~/.claude/skills/`. If your harness has no skills, add one line to its always-on file (AGENTS.md or equivalent): "for making work, read `skills/craft/SKILL.md` first". Tool-by-tool differences (sub-agents, parallel work, model choice): `skills/craft/references/harnesses.md`.

Start with `craft`; it points to the others and has a glossary of the few field terms. Install all nine together, because they refer to each other by name.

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

Stages are tools, not ceremony: a few-line fix needs only build and verify. A failed check feeds the next design; two returns at the same place open `craft-stuck`. The skills refer to each other by name. Where they speak of handing work to a sub-agent, that is optional: if your harness has none, do the same steps yourself.

## Questions and answers

**Who is it for?**
Someone who asks an AI coding agent to make something (a feature, a tool, a sound, a picture, a piece of writing, a research approach) and wants it to check real examples first and to verify the result, instead of making one pass.

**What do I need first, and what does it cost?**
A tool that reads SKILL.md files. Tested in Claude Code; other tools in the table are format-supported (paths checked against their docs). The skills are plain text: the repository has no scripts. No paid service besides the agent tool you already use. MIT-licensed.

**How is it different from nearby tools?**
- obra/superpowers describes a software-development workflow (design, plan, test-first, a sub-agent per task). craft is not tied to software: the same stages are written for a sound, a picture or a text as well.
- mattpocock/skills is a set of skills "to do real engineering". craft's stages (benchmark, why-why, swot, design, build, verify, review, stuck) are not limited to engineering.

**What does a session look like?**
You ask: "I want to rebuild this tool; where do I start?" The agent opens `craft` and picks stages by the size of the job: a few-line fix uses build and verify only; adding one part uses benchmark (reusing earlier notes), design, build, verify; a new or rebuilt thing uses all stages.

## License

MIT. See `LICENSE`. No third-party text is included.

---

## 日本語

エージェント用のスキル集（Agent Skills 形式。Claude Code、Codex、Gemini CLI などで使えます）。何かを作る仕事を、段（本物を集める、根を割る、空きを見つける、決める、作る、確かめる、出す、詰まった時）に分けて、各段の要点とよくある外れを短くまとめています。`skills/` の中身を、お使いの道具のスキルの置き場に写して（または symlink して）使います。入口は `craft` です。仕事の大きさに合わせて、使う段を減らしてください。MIT ライセンス。

### よくある質問

- **誰のための物?** AI のコーディング・エージェントに何かを作らせる人（機能、道具、音、絵、文章、調べ方）。作る前に本物の例を調べ、作った後に確かめさせたい人。
- **前もって要る物、お金は?** SKILL.md を読む道具（Claude Code、Codex CLI、Gemini CLI など）。この倉は文章だけで、スクリプトも有料サービスもありません。MIT ライセンス。お使いの AI の利用料は、この倉の外です。
- **似た物との違いは?** obra/superpowers はソフトウェア開発の手順（設計、計画、試験先行、仕事ごとの子エージェント）を書いています。craft は、音や絵や文章にも同じ段を使えるように書いてあります。
- **例:** 「この道具を作り直したい、どこから?」と頼むと、仕事の大きさで段を選びます。数行の直しは build と verify だけ、部品を一つ足すなら benchmark（前の調べを引く）、design、build、verify、新しく作る・作り直すなら全部の段。

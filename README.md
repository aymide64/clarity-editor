# clarity-editor: a free, open-source Grammarly alternative for Claude, Cursor, and AI agents

**An agent skill that proofreads and edits your writing without rewriting you.**
Get grammar fixes, clearer sentences, and an explanation of each key change, right
inside the AI agent you already use. No extra app or subscription to buy.

Ask an AI to "improve" a paragraph and you often get someone else's paragraph:
new claims, a new tone, and words you would never use. `clarity-editor` gives
Claude a copyeditor's rules instead. It fixes errors, cuts padding, and
strengthens verbs. It keeps your facts, your voice, and your formatting.

It is one Markdown file of instructions plus worked examples, with no scripts to run.

## Quick install

```bash
npx skills add aymide64/clarity-editor
```

That one command finds the coding agents on your machine (Claude Code, Cursor,
Codex, and others) and installs the skill for them. It needs
[Node.js](https://nodejs.org) and uses the open-source
[`skills`](https://github.com/vercel-labs/skills) installer. Add `-g` to install it
for every project instead of only the current one.

For Claude.ai and Claude Desktop, or to install without Node, see
[Other ways to install](#other-ways-to-install).

## Before and after

**Before**

> Due to the fact that there was a delay with the vendor, we was not able to start testing until Thursday, which means that the launch date is going to have to be moved from March 3 to March 10.

**After**

> Because of a vendor delay, we couldn't start testing until Thursday, so the launch has to move from March 3 to March 10.

Results from the three full benchmarks in [examples.md](examples.md):

| Text | Original | Edited | Reduction |
| --- | --- | --- | --- |
| Work email | 193 words | 121 words | 37% |
| Technical passage | 163 words | 99 words | 39% |
| Casual blog intro | 170 words | 136 words | 20% |

The blog intro shrinks least on purpose: most of its extra words are the author's
voice.

## Tested: Claude with and without the skill

We gave Claude the same draft twice, in separate incognito chats on Claude.ai (Opus
5.6, December 23, 2026). One chat had `SKILL.md` attached and was told to follow it.
These are the real replies.

### Test 1: a work update

![Side-by-side Claude replies to a work update, without and with clarity-editor](https://raw.githubusercontent.com/aymide64/clarity-editor/main/assets/test-1-work-update.png)

| In the draft | Without the skill | With the skill |
| --- | --- | --- |
| "the signup page was changed" (no one named) | "**we** changed the signup page" | "the signup page was changed" |
| "we think might be related" | "We haven't confirmed that the change is the cause" | "We think the two might be related" |
| "honestly I'd lean towards yes" | "I lean towards yes" | "honestly I'd lean towards yes" |

### Test 2: a casual post

![Side-by-side Claude replies to a casual post, without and with clarity-editor](https://raw.githubusercontent.com/aymide64/clarity-editor/main/assets/test-2-casual-post.png)

| In the draft | Without the skill | With the skill |
| --- | --- | --- |
| "ok so I finally" | "OK, so I finally" | "ok so I finally" |
| "it kinda wrecked me" | "It kinda wrecked me" | "it kinda wrecked me" |
| "6 times" | "six times" | "6 times" |

**What this shows.** Claude already edits well by itself, and in both tests its
plain version was shorter. The skill's gain is control: it stayed closer to the
author's certainty and voice, and it listed the changes by category with reasons.

**What it doesn't show.** This is two drafts with one run each, not a benchmark.
Word counts marked "about" are Claude's estimates. In test 2 it said 82 to 71 words
(13%), and the real count is 85 to 75 (12%).

Each image joins screenshots of the two chats. We hid the reply box and browser
overlays so they didn't cover the text, and added the labels at the top.

## What you get

By default, every edit returns three things:

1. **Edited Text**: a clean revision, ready to use.
2. **Edit Summary**: the key changes by category, each with a short
   `before -> after`, so you learn why the edit was made.
3. **Stats**: original and edited word counts, and the percentage cut.

### Short note mode

Want the edit without the full report? Ask for a **short note**:

> Proofread this, short note: ...

You get the edited text, then a sentence or two on what changed and the word count.
The editing rules are the same; only the report shrinks. If something needs your
attention, a "Please check" line still appears. The mode stays on for the
conversation until you ask for the full report.

![The same draft edited with the full report and in short note mode](https://raw.githubusercontent.com/aymide64/clarity-editor/main/assets/report-modes.png)

These are real replies from separate chats, so the edited wording differs slightly.
In the short note, Claude's estimate of 75 to 53 words is off: the real count is 78
to 55, still 29% shorter.

Asking to "make this shorter" is different. That trims your writing and keeps the
full report.

## Other ways to install

### Claude.ai and Claude Desktop

Download
[`clarity-editor.zip`](https://github.com/aymide64/clarity-editor/releases/latest/download/clarity-editor.zip),
then in Claude open **Customize > Skills**, click **+**, then **+ Create skill**,
then **Upload a skill**, and choose the ZIP.

Skills need code execution, so turn on **Code execution and file creation** in
settings if skills are greyed out. On Team and Enterprise plans, an owner may need
to allow uploads. Use the release ZIP rather than GitHub's **Code > Download ZIP**,
which names the folder `clarity-editor-main`.

### Claude Code without Node

macOS, Linux, or Git Bash:

```bash
git clone https://github.com/aymide64/clarity-editor.git ~/.claude/skills/clarity-editor
```

Windows PowerShell:

```powershell
git clone https://github.com/aymide64/clarity-editor.git "$HOME\.claude\skills\clarity-editor"
```

This installs the skill for all your projects. To share it with one project's
team, put the folder in that project's `.claude/skills/` instead.

## Use

Claude picks the skill up from ordinary requests:

- "Proofread this email before I send it."
- "Tighten this paragraph: ..."
- "Cut the fluff from `docs/intro.md`."
- "Just fix the typos, nothing else."

In Claude Code you can also call it directly with `/clarity-editor`, or
`/clarity-editor short` for short note mode.

## What it will and won't do

| It will | It won't |
| --- | --- |
| Fix grammar, spelling, and punctuation | Add facts, examples, or claims |
| Cut wordy phrases, redundancy, and filler | Strengthen or drop your hedges |
| Prefer active voice when the actor is known | Invent an actor to avoid a passive |
| Turn "make a decision" into "decide" | Turn casual writing formal, or the reverse |
| Split tangled long sentences | Touch code blocks, URLs, or technical terms |
| Flag ambiguous sentences for you | Add stock AI words such as "delve" or "tapestry" |

These are instructions to a language model, not guarantees. Read the result before
you send anything important.

## Files

| File | Purpose |
| --- | --- |
| `SKILL.md` | The instructions Claude follows |
| `examples.md` | Worked examples in both report modes |
| `assets/` | Screenshots used on this page |
| `README.md` | This page |
| `LICENSE` | MIT License |

## Contributing

Issues and pull requests are welcome. For a bad edit, include the source text, the
output, and what you expected. For a rule change, add a before-and-after pair that
shows why it helps.

## License

[MIT](LICENSE). This is an independent project, not affiliated with or endorsed by
Grammarly or Anthropic.

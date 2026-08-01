# taste-starter

## What this is

One file that teaches your AI your judgment.

Every AI is trained on everyone's taste. That's a floor, not your standard. Borrowed taste gets you an average output. Yours compounds: the more of your judgment you write down, the more the work comes back sounding like you.

This is the file that holds it.

## The method

Three lists, then a gate.

**BANNED.** What you never want. Start here, it's the fastest to write. You already know the words, layouts, and behaviors that make you flinch. Write at least ten.

**ANTI-PREFERENCES.** Not banned, but wrong for you. The technically-fine, feels-off list. What you hate is easier to encode than what you love, so mine that.

**ALWAYS.** What must be true in everything. Keep this list short. If it's long, it's not standards, it's a wishlist.

**The critique gate.** The list is useless if the AI doesn't check against it. The gate makes the check mandatory: review the output against every rule before showing you, fix violations first, flag anything uncertain.

## Wiring it up

### Claude Code

1. Put `TASTE.md` in your project root.
2. Add to `CLAUDE.md`:
   ```
   Read TASTE.md before producing any output. The critique gate applies to everything.
   ```

Put `TASTE.md` in `~/.claude/` and reference it from your global `CLAUDE.md` to make it apply across every project, not just one.

### Codex

Same file. Reference it from `AGENTS.md`.

### Anything you build

It also works for agents and tools you build yourself. Any system that works for you should know your standards. Load the file, apply the gate.

## The living part

The file is only as good as you keep it. Every time you correct the AI, ask one question:

> One-time note, or forever rule?

One-time notes stay in the chat. Forever rules go in the file the same day, while you still remember why.

## The wrong log

Forever rules are easier to spot when you have a record. `WRONG-LOG-template.md` is that record: one line per mistake, date, what went wrong, which tool. You write it in ten seconds and never think about it again until the monthly read.

The log feeds the taste file. Read a month of it, find what keeps repeating, and turn those lines into rules. Mistakes become rules, and the file gets sharper without you having to invent it from memory.

## Keep it about the work

The best version of this file is short. Not a manifesto, not your brand voice, not aspirations. Just the standards you actually build by. If a line isn't something you'd reject work over, cut it.

---

This is the starter. The full system I run, per-format critique gates, the feedback loop, the content rules, is coming.

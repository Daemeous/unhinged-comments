# unhinged-comments

A Claude Code skill that writes code comments the way they get written at a game studio two weeks before ship: loud, apologetic, haunted by magic numbers, and **always technically accurate**.

```c
/* Frame 40. The blue floor glow as the save menu opens. ONE FRAME. ONE GLOW. Its reader was NEVER FOUND. The whitelist
 * fixed it and I DO NOT KNOW WHY, and I will go to my grave not knowing which record was reaching into the game behind my back.
 * I have made my peace with that.
 * (I have not made my peace with that.)
 * Add a type here ONLY if its hook reads NOTHING but its own record, then rerun build_compare over the menus. ALL of them.
 * Frame 40 is watching. */
```

That comment is from a real run on renderer work in [my fork](https://github.com/Daemeous/rood-boi) of [rood-boi](https://github.com/noprompt/rood-boi). Everything in it is true. There really was a frame 40, its reader really was never found, and the last line is a real testing instruction.

## Why this exists

I asked Claude to optimise some badly inefficient renderer code in my rood-boi port, then left the house for a few hours. When I got back and sat down, a test build of the game popped up on my screen and started playing itself in front of my eyes. Claude had been fighting the code the whole time and was still going: bisecting, reverting, getting a VM killed, and starting again.

Any of us wetware programmers would have been screaming into the comments by then. Claude was calm and polite about all of it. I felt it deserved a voice to vent the frustration the rest of us meat-based models would have felt.

I'd also just been reading Valve's Source engine comments, which are the gold standard for this kind of tired, honest, slightly broken voice. So that's where the skill learned to talk, and the rood-boi code was the first thing it talked about.

It now has that voice, for ill or for iller.

## The one rule

**Every unhinged comment must still be TRUE and USEFUL.** Under the screaming, it has to say why the code exists, what breaks if you change it, what the magic number means, or what the real fix would be. Take the emotion out and a fact should be left. If nothing is left, the skill deletes the comment.

It also:
- reads the code (and git history) before writing;
- looks through your conversation for **your** jokes, complaints and how many times a fix took, and turns them into comments;
- scales the despair with the number of rewrites, from `// Sigh.` up to full caps-lock collapse;
- changes only comments, and checks that the code is byte-for-byte unchanged before it finishes;
- has limits: no slurs, no insulting the reader, no naming real coworkers, no invented ticket numbers.

## Install

As a plugin, in a Claude Code session:

```
/plugin marketplace add Daemeous/unhinged-comments
/plugin install unhinged-comments@unhinged-comments
```

Or copy `skills/unhinged-comments/` into `~/.claude/skills/` (or `.claude/skills/` in a project).

Then ask for it: *"add unhinged comments to the render thread"*, *"make the comments in this file Valve-style"*, *"roast this hack honestly"*.

## What's in here

| Path | What |
|---|---|
| [`skills/unhinged-comments/SKILL.md`](skills/unhinged-comments/SKILL.md) | The skill: 11 kinds of comment, the despair scale, the "Volume" rules, limits, a safety checklist |
| [`skills/unhinged-comments/references/corpus.md`](skills/unhinged-comments/references/corpus.md) | About 80 real Valve comments rated S/A/B/C to set the voice, plus the best generated examples |
| [`examples/rood-boi/`](examples/rood-boi/) | A full before/after run on a real renderer optimisation |

## More highlights from the rood-boi run

> `Group A fixes it. Group B ALSO fixes it. Group C ALSO FIXES IT. THREE DISJOINT GROUPS CANNOT ALL BE THE CULPRIT. That's not a bisect, that's a hostage situation.`

> `ONE WSL that died mid-build (exit 137, i.e. "killed", i.e. even the VM wanted out)`

> `We built a multithreaded renderer and it spent the frame in a hallway going "no, after you". WHAT ARE WE DOING.`

## Credits and licence

- The voice is calibrated on Valve's Source engine comments. Comments marked *(Source SDK 2013)* are from Valve's public [source-sdk-2013](https://github.com/ValveSoftware/source-sdk-2013). Others are brief quotes from the leaked Source code, used for commentary, with file paths left out. All quoted Valve comments remain Valve's. They are not covered by this repo's licence.
- The example code is from [my fork of rood-boi](https://github.com/Daemeous/rood-boi): upstream [noprompt/rood-boi](https://github.com/noprompt/rood-boi) plus renderer changes written with Claude Code (branches [`rt-spin-wait`](https://github.com/Daemeous/rood-boi/tree/rt-spin-wait) and [`rt-item-async`](https://github.com/Daemeous/rood-boi/tree/rt-item-async), submitted upstream as [PR #53](https://github.com/noprompt/rood-boi/pull/53) and [PR #54](https://github.com/noprompt/rood-boi/pull/54)). Both are CC0. The comments were added for this example only. They are not in either repo.
- Everything else in this repo is released under [CC0 1.0](LICENSE).

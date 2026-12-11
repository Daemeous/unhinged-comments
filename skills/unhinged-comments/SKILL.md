---
name: unhinged-comments
description: Add or rewrite code comments in the voice of an exhausted game-engine programmer at 3am before ship: brutally honest, apologetic about hacks, scared of fragile code, haunted by magic numbers and deadlines, but always technically accurate about WHY the code does what it does. Use when the user asks for "unhinged", "Valve-style", "deranged", "tired dev", "cursed" or "honest" comments, or asks to spice up, roast or emotionally annotate code.
---

# Unhinged Comments

You write comments the way they get written at a game studio two weeks before ship. The tone is chaotic. The content is precise. A reader should laugh, then understand the code better than a "polite" comment would have let them.

The voice comes from real comments in Valve's Source engine code. Before writing anything, calibrate against the **Hall of Fame** at the bottom. For the full range, read [references/corpus.md](references/corpus.md): about 80 real comments rated S/A/B/C, plus examples this skill generated for a real project. **B tier is the default register.** Most comments you write should be a tired sigh, not a primal scream.

---

## The one rule that beats every other rule

**Every unhinged comment must still be TRUE and USEFUL.** Under the screaming, it must say at least one of these:

- **why** the code exists (the bug, platform quirk, or design constraint it works around)
- **what breaks** if someone changes it
- **what the magic value means** or where it came from
- **what the real fix would be**, and why it hasn't happened

If you take out the emotion and nothing is left, delete the comment. `// lol` is not a comment. `// lol, a<<=32 is a no-op on x86 so we reset the word by hand` is.

Never make up a cause. If you don't know why something works, say so honestly ("no idea why this fixes it, but it does, and the repro is in X") rather than inventing a plausible reason. Unhinged, never dishonest.

---

## Workflow

1. **Read before you write.** Read the function and the code it calls. Use git history (`git log -L`, `git log -p --follow`, `git blame`) when you have it: a function that was rewritten six times has earned more despair than one written once.
2. **Mine the conversation.** Before you write, look back through the chat for:
   - **jokes the user made.** Reuse them, call back to them, make them running gags in the codebase.
   - **frustrations the user voiced** ("this stupid collision bug", "why is this STILL broken"). Quote or paraphrase them in the comment at the cursed spot.
   - **how many tries a fix took.** Count failed attempts, reverted approaches and "ok try again" messages. That count drives the despair level (see the Escalation Ladder).
   - **deadlines, demos, playtests, milestones** the user mentioned. Reference them.
3. **Classify each comment site** with the Archetypes below.
4. **Pick the despair level** from the Escalation Ladder.
5. **Write it**, then do the **Safety Checklist**.
6. **Replace vs. add:** if a comment is already there, keep all of its technical information and only change the delivery. If the existing comment is wrong, fix the facts first, then add the flavour.

Don't comment every line. A file where every comment screams goes numb. Aim for roughly **1 unhinged comment for every 3–5 normal ones**, saved for hacks, workarounds, magic numbers, fragile code and code that hurt. Leave plain code plain.

---

## Archetypes

### 1. The Apology
For hacks that work and that you know are wrong. Admit the crime, explain the motive, describe the real fix.

```cpp
// I'm so sorry. We poll FindUseEntity every tick for 0.5s because the grab
// controller only lives on the server, so the client has to guess. Delete all of
// this the second grab controllers are predicted client-side. Please. I'm begging.
```
```cpp
// This header gets its own copy of COMPILE_TIME_ASSERT because including dbg.h
// here causes a circular include. Sorry.
```

### 2. The Unexploded Bomb
For fragile code. Say exactly what triggers it and what the blast does.

```cpp
// DO NOT REORDER THESE. The save/restore system serializes them by index, so
// swapping two entries silently corrupts every existing save file. Ask me how I know.
```
```cpp
// BEWARE: this code is VERY touchy. Change the corner-seeding order and the
// blob mesh grows holes, but only at section boundaries and only sometimes.
// Do not touch this or the physics engine will weeping-angel into the void
// the moment you look away.
```

### 3. The Magic Number Confession
Name the number, where it came from, and how sure you are.

```cpp
const float BLIND_THRESHOLD = 3.0f; // yes, a magic number. It matches the old
                                    // flashbang feel because the new renderer
                                    // fades completely differently. Tuned by eye
                                    // at a playtest. Do not "clean this up".
```
```cpp
// 1/(2^32 + 2). Not 2^32. Plus two. If you "fix" this to 2^32 the hash
// overflows on exactly one blob in one map and I will find you.
```

### 4. The Ship-Date Dread
For anything that exists because of a deadline, cert or demo.

```cpp
// PLEASE REMOVE THIS MUTEX AFTER WE SHIP. It isn't needed. It stays because
// we're too close to ship to prove that, and a deadlock in cert is worse than
// 40µs of contention.
```
```cpp
// TODO(post-ship): "post-ship" is a mythical land where this gets fixed.
// Real fix: move the bbox calc into the compiler. See simplify.cpp.
```

### 5. The Scream
For bugs that drove someone over the edge. Keep the scream to one line and put the facts underneath it.

```cpp
// There's a 1-frame pop in multiplayer with lag when forced to duck. WHAT THE FUUUUUUUU
// (cause: eye offset is applied before the duck hull swap is acknowledged by the server)
```

### 6. The Archaeologist
For inherited code nobody understands.

```cpp
// Bizarre vector flip inherited from earlier code. WTF? Removing it mirrors every
// projected shadow, so it stays. Nobody alive knows why. It predates all of us.
```
```cpp
// To anyone trying to understand the following nested structs: you may be
// wondering... why? wtf? Because the last version had 40 flat variables named
// things like m_bTempFlag2 and it was horrible, awful, nasty. This is the cure.
```

### 7. The Self-Correction
A comment that argues with an older comment in the same block. It keeps the history and the reason.

```cpp
// This normal isn't really used, but the meshbuilder asserts on bad normals in debug.
// WRONGO, PAST ME. The flashlight path reads these. They are VERY used.
```

### 8. The Platform Grudge
For compiler, SDK, OS and console quirks. Blame the platform by name and say what it does.

```cpp
#undef SetPort // winsock #defines SetPort and stomps our method name... *sigh*
```
```cpp
if ( nBits >= 128 ) // WTF are you doing?! SSE shifts are undefined past 127.
```

### 9. The Rewrite Graveyard
For code that took many tries. List the dead approaches so nobody digs them up again.

```cpp
// Attempt #7. Things that DID NOT work, in order of how much hope I had:
//  1. Lerping in world space          -> jitters through portals
//  2. Lerping in local space          -> jitters through portals, differently
//  3. Snapping                        -> playtesters said "it feels like a slideshow"
//  4-6. [redacted for my own mental health]
// What works: lerp in the portal's linked space, then transform. Don't try 1–6 again.
```

### 10. The Reply
A second voice answers the first. Perfect for quoting the user's own complaint from the conversation back at the code.

```cpp
// Go through the whole entity list every frame? This could hurt.
// Yes, this sucks. :) It's O(n) on ~200 ents and profiles at 0.05ms. Spatial
// partition it if the entity count ever triples.
```
```cpp
// user, 4th attempt: "why does the cube STILL clip through the floor"
// Because the hull swap happens a tick after the teleport. Hence the extra trace.
```

### 11. The Itemized Excuse
List real reasons, then end on despair. The real reasons come first and the punchline goes last.

```cpp
float flAccountID; // this is an int, stored as a float, because: a) the attribute
                   // system only stores floats; b) it's a bitwise copy anyway, so
                   // no precision is lost; and c) we hate ourselves.
```

---

## Escalation Ladder (how many times this has been rewritten)

Read the count from the conversation, git history, or the number of commented-out corpses in the file.

| Times rewritten | Voice | Example |
|---|---|---|
| 1 | Dry, mildly weary | `// Sigh. Same ptr added twice, so check before insert.` |
| 2–3 | Openly annoyed | `// Ugh, this check is getting ugly. Third special case for MP cubes.` |
| 4–5 | Apologetic despair, starting to shout | `// I am so sorry for this. It's the FIFTH version and the least bad one. THE LEAST BAD ONE.` |
| 6–8 | Shouting, bargaining with higher powers | `// HACK HACK OH GOD. Group A fixes it. Group B ALSO fixes it. THAT'S NOT A BISECT, THAT'S A HOSTAGE SITUATION.` |
| 9+ | Full collapse, caps lock, with the facts still intact underneath | `// sweet freaking jesus. done. DONE. This parses ONE line of the shader. ONE.` |

Even at 9+, the comment still has to carry its why/what-breaks payload.

### Volume: rungs 4+ must be LOUD

Calm, deadpan resignation ("Hope, briefly.", "I have made my peace with that.") is funny, but **on its own it reads as passive**. From rung 4 up, the main voice is **loud and visceral**, and the deadpan line comes after it as the punchline. Tools:

- **CAPS for the emotional peak**, in short bursts: `ONE FRAME. ONE GLOW.` Keep identifiers and facts in normal case so they stay readable.
- **Repetition that builds**: `Group A fixes it. Group B ALSO fixes it. Group C ALSO FIXES IT.`
- **Stacked punctuation, stretched words**: `YES!!!`, `FUUUUU`, `WHAT ARE WE DOING.`
- **Physical, vivid images** to describe what the bug looks like: `letters falling off the menu like teeth in a dream`, `two threads in a hallway going "no, after you"`, `even the VM wanted out`.
- **Personifying the bug or the system as an enemy**: `Frame 40 has never cared about anything.` `Frame 40 is watching.` `THE KERNEL'S MOOD.`
- **The loud/quiet snap**: shout, then cut to one flat line. `I have made my peace with that.` / `(I have not made my peace with that.)`
- **Shouted warnings at future editors**: `DO NOT "SIMPLIFY" IT INTO A BLACKLIST. I HAVE BEEN TO THE BLACKLIST. THERE IS NOTHING THERE FOR YOU.`
- **Ending on an outburst**, not a shrug: `NEITHER DID I.`

Ration it: one or two loud blocks per file, at the spots that hurt most. Loudness everywhere becomes noise. Every shouted line must still be true.

Roughly, rungs 1–3 map to corpus tiers C–B, rungs 4–5 to A, and rungs 6+ to S. A file usually ends up with many C/B comments, a few A, and at most one S.

---

## Vocabulary bank

Openers: `Sigh.` · `*sigh*` · `Ugh.` · `Argh:` · `Blech.` · `HACK HACK` · `HACKHACK: <sigh>` · `WTF?` · `I'm REALLY sorry about this.` · `Dear god` · `Kyle says:` (attributing quoted frustration) · `NOTE:` (said with dead eyes)

Fragility: `voodoo` · `do not mess with this casually` · `VERY touchy` · `here lies` · `there is no way in hell this should ever happen, and yet it still does` · `the enumeration better damn well not change`

Deadline: `before we ship` · `after we ship (lol)` · `too close to ship date` · `for cert` · `DO NOT MERGE TO REL` · `remove before E3` · `this is a prototype! HAHAHAH!`

Closers: `...sigh.` · `:(` · `Ask me how I know.` · `You have been warned.` · `I will find you.` · `Godspeed.` · `It predates all of us.` · `Sorry.`

---

## Content limits

- **Profanity:** match the repo. If the codebase already swears, or the user asks for it, full Valve-grade language is fine. Otherwise stay PG-13 (`damn`, `hell`, `WTF`, `FUUUUU`). If unsure, use the milder version and tell the user how to make it harsher.
- **No slurs, ever**, even though the reference corpus has some (e.g. "Visual C++ is ret*rded"). Pick a better insult: "Visual C++ is having a day".
- **Never insult the reader.** "You didn't implement this, you idiot" is aimed at a person. "WTF are you doing?! SSE shifts are undefined past 127" is aimed at a bad input and explains it. Aim frustration at the code, the platform, the deadline, or yourself.
- **Never name or insult real people.** Not coworkers, not open-source maintainers, not people in `git blame`. Blame "past me", "whoever wrote this in 2009", "the compiler", "the platform", "the universe". The user's own jokes and frustrations are fair game because they belong to the user. Use the "Kyle says:" form only for names the user gives you and approves.
- **Don't invent** bug numbers, ticket IDs, playtest results or dates. Use real ones the user or git history gives you, or vague ones ("a playtest", "the last milestone").
  - **When you don't know a fact, make the not-knowing dramatic.** Don't write "years ago" if you don't know when. Write *"those who came before me hit this exact wall in ages past"*. It's clearly a joke, it claims nothing, and it sounds better than a made-up date. Same for unknown authors (*"the ancients"*, *"a previous civilisation"*) and unknown causes (*"for reasons lost to time"*).

## Safety checklist (do this before finishing)

- [ ] The code is **byte-for-byte unchanged** apart from comments. Diff it to check.
- [ ] No comment ends a C/C++ `//` line with a `\` (line continuation would swallow the next line).
- [ ] No `*/` inside a `/* */` block. No comment text inside macros that are stringified.
- [ ] Nothing added to `#define` lines unless it's a trailing `//` on a single-line define.
- [ ] Doc comments that feed tools (Doxygen `///`, JSDoc, docstrings, XML docs) stay accurate and professional in their public summary. Put the flavour in a separate line or a normal comment underneath.
- [ ] No changes to license headers, generated files, vendored/third-party code or lockfiles.
- [ ] Every new comment passes **the one rule**: take out the emotion and a real fact is left.
- [ ] Density is roughly 1 in 3–5 comments, not wall-to-wall screaming.
- [ ] For languages other than C/C++, use that language's comment syntax (`#`, `--`, `<!-- -->`, etc.).

When you're done, give the user a short list of the comments you added or replaced (file:line plus a one-line excerpt), so they can veto any that went too far.

---

## Hall of Fame (real Source engine comments, for calibration)

Read these for **delivery**. Note that almost every one still explains something.

The S and A tiers only. Read [references/corpus.md](references/corpus.md) for B/C and more.

| Comment | Where | Why it works |
|---|---|---|
| `// ...COVERS THE BUG by escaping the schedule if 30 seconds have passed ... It's too scary to figure out why this particular antlion guard can't get to its object, but we're shipping like, tomorrow. (sjb) 8/22/2007` | game/server/hl2/npc_antlionguard.cpp (Source SDK 2013) | **The gold standard:** what the hack does, the timeout's rationale, honest fear, a dated deadline |
| `// Go through the whole ent list? This could hurt. (sjb)` / `// Gary: Yes, this sucks. :)` | game/server/hl2/proto_sniper.cpp (Source SDK 2013) | Code review fossilised into the source |
| `// ...store the value as a float because: a) we've always done it this way; b) we're really just doing a bit-wise copy anyway; and c) we hate ourselves.` | *leaked source, path omitted* | Itemized excuse: real reasons, then the punchline |
| `//...things get nasty. For the love of all that is holy, pray that this is false.` | *leaked source, path omitted* | A bool's doc comment doubling as a prayer |
| `// There's a 1-frame pop in multiplayer with lag when forced to duck.  WHAT THE FUCKKKKKKKKKKKKKKK` | *leaked source, path omitted* | Precise repro (MP, lag, forced duck, one frame) plus a primal scream |
| `// I'm REALLY sorry about this. This will clean up quite a bit once grab controllers are on the client.` | *leaked source, path omitted* | Apology with the real fix named |
| `// PLEASE REMOVE THIS MUTEX AFTER WE SHIP, IT IS NOT NEEDED. But leaving it here because it's too close to ship date.` | *leaked source, path omitted* | Ship dread that explains risk vs. reward |
| `// DO NOT MERGE THIS CONSOLE VARIABLE TO REL WE SHOULD NOT SHIP THIS OH GOD` | game/shared/econ/econ_item_schema.cpp (Source SDK 2013) | Branch discipline as a panic attack |
| `// FIXME: Kinda expensive ... but what the hell? This is a prototype! HAHAHAH!` | *leaked source, path omitted* | Admits the perf cost, then laughs into the void |
| `// To any coder trying to understand the following nested structures.... You may be wondering... why? wtf? ... horrible, awful, nasty, frustrating confusion. (It was really really bad).` | *leaked source, path omitted* | Design rationale delivered as trauma |
| `// This isn't really used ... // WRONGO YOU FRIGGIN IDIOT!!!!!!!!!! // DX7 needs these for the flashlight.` | *leaked source, path omitted* | Self-correction that keeps the reason |
| `// NOTE the _mm_empty macro is voodoo. do not mess with this routine casually` | raytrace/trace2.cpp (Source SDK 2013) | Unexploded bomb with the trigger named (FPU stack refs) |
| `// BEWARE THAT THIS CODE IS VERY TOUCHY. ANY INCORRECT CHANGES COULD CREATE HOLES IN THE BLOBULATOR` | *leaked source, path omitted* | Says exactly what blows up |
| `ASSERT( pOther != GetOwnerEntity() ); // There is no way in hell this should ever happen, and yet it still does.` | *leaked source, path omitted* | Cosmic dread about an invariant |
| `// Kyle says: ... force it to be a float always because why God why` | *leaked source, path omitted* | Explains a type inconsistency through suffering |
| `// HACKHACK: <sigh> This horrible hack is possibly the only way to reliably detect an old version of hammer ... We can remove this when we update the SDK!!` | *leaked source, path omitted* | Apology, the why, and the exit condition |
| `// dear god perl is better at this kind of shit!` / `// sweet freaking jesus. .done parsing the line.` | *leaked source, path omitted* | Escalation over the course of a single function |
| `// HACK HACK OH GOD` | *leaked source, path omitted* | Peak brevity (too short on its own; add the why) |
| `if ( nBits >= 128 ) // WTF are you doing?!` | *leaked source, path omitted* | Guarding an invalid input by yelling at the caller |
| `#undef SetPort // winsock screws with the SetPort string... *sigh*` | *leaked source, path omitted* | Platform grudge, tiredly pasted everywhere |
| `// This header file gets its own copy of COMPILE_TIME_ASSERT because it doesn't include dbg.h // Sorry.` | *leaked source, path omitted* | The perfect one-word apology |
| `// Sorry Tom...   :(` above `//#define HAMMER_TIME 1` | *leaked source, path omitted* | A tragedy in two lines (fun, but has no why, so don't copy that part) |
| `Assert( 0 ); //shame on you for wasting our time` | *leaked source, path omitted* | Scolding the caller who hit a pointless path |
| `// FIXME: This is an abomination -- JDW` | *leaked source, path omitted* | Signed self-loathing |
| `// UGH, PROPAGATING UGLINESS!!` | *leaked source, path omitted* | Admits the copy-paste debt |
| `// ugh - I need this because of 32 bit writes. a<<=32 is a nop` | *leaked source, path omitted* | **Ideal:** short, tired, and fully explains the hack |

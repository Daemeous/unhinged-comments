# Example: rood-boi's map renderer

A real run of the skill on three files from [rood-boi](https://github.com/noprompt/rood-boi) (CC0), right after the work on [issue #50](https://github.com/noprompt/rood-boi/issues/50): the classic map was slow on Windows.

## What actually happened

The skill gets its material from the real history of the code. This is the history it was given:

- **The mailbox (PR #53, `render_thread.c`).** The game thread handed the renderer one draw item at a time, about 3000 per picture, and waited on a condition variable each time. With winpthreads every hand-off was a kernel sleep and wake. Profile: game thread ~55% in `pc_rt_drain`, renderer ~69% idle. Fix: spin for up to 50 µs before sleeping. Map: 8.7 → 4.1 ms. Worked first try.
- **Batching (PR #54, `boot_runtime.c` + `hw_cmd.c`).** It stopped syncing after every item. Finding which records secretly read game state took **six approaches**:
  1. reading the code;
  2. a never-sync diagnostic (30/409 map frames wrong);
  3. a blacklist (map fixed, data frame 40 still wrong);
  4. a bisect by record type that lied, because `C_STREAM` is recorded on every item;
  5. syncing redraw items;
  6. finally, a whitelist.

  Frame 40's reader was never found.
- **Along the way:** WSL died mid-build (exit 137), an upstream change froze the Windows tests whenever someone touched the PC, and Windows thread-wake latency turned out to vary from day to day.
- **Result:** the map went from ~9-11 ms to ~3.6 ms per frame on an RTX 4070, released overnight while the user slept.

## Files

- [`unhinged.diff`](unhinged.diff): every change. **Only comments changed.** With comments stripped, the code is identical.
- [`after/`](after/): the three files with the new comments.

The diff also shows the skill's quieter side. It wrote a B-tier note at `ROOD_ITEM_SYNC`, and writing it turned up a real config trap: setting `ROOD_ITEM_SYNC=2` silently selects mode 1.

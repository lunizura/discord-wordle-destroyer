<p align="center">
  <img src="assets/logo.png" width="130" height="130" alt="Pixel Prism Logo" />
</p>

<h1 align="center">discord-wordle-destroyer</h1>

<p align="center">
  A frosted-glass Wordle solver in C built with Raylib to stop losing to my friends on Discord.
</p>

<p align="center">
  <a href="https://github.com/lunizura/discord-wordle-destroyer/actions/workflows/build.yml">
    <img src="https://github.com/lunizura/discord-wordle-destroyer/actions/workflows/build.yml/badge.svg" alt="Build Status">
  </a>
  <img src="https://img.shields.io/badge/Language-C99-00599C?style=flat-square&logo=c" alt="Language">
  <img src="https://img.shields.io/badge/GUI-Raylib%206.0-white?style=flat-square" alt="Raylib">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square&logo=windows" alt="Platform">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License">
</p>

---

## Why I made this

Made this during the break after graduating high school while waiting for college to start. My friends were running Wordle games in our Discord server every night and consistently beating me, so I decided to use the free time to finally learn some C, do something with Shannon entropy, and build a desktop solver so I'd stop losing.

---

## What it does

* **Frosted Glass UI:** Dark indigo background with floating ambient light orbs and translucent glass panels.
* **120 FPS animations:** 3D tile flips, springy hover effects, and responsive typing feedback.
* **Shannon Entropy:** Calculates the mathematically best guess by seeing which word cuts down the remaining candidates the most.
* **Two wordlists:** 
  * *NYT Mode:* The 2,315 curated words for normal daily Wordle.
  * *Discord Wide:* 14,855 Scrabble words, because Discord bots like to pick weird obscure words.
* **Procedural audio:** Key clicks, tile pops, flip sounds, and victory chime are synthesized in C math at runtime. No external audio files.
* **Single `.exe`:** Standalone ~2 MB binary. No install needed.

---

## Solver demo

The solver core (`src/solver.c` + `src/words.c`) has no Raylib dependency, so it
can be compiled and run headless. This capture is real output from that core in
NYT mode with the demo secret `stiff` (raw text: [`docs/assets/solver-demo.txt`](docs/assets/solver-demo.txt)):

![Headless solver demo: entropy-ranked recommendations after slate/GBBYB and stunk/GGBBB](docs/assets/solver-demo.png)

### How the entropy ranking works

For every candidate guess, the solver simulates the feedback that guess would
receive against each remaining word. There are 3^5 = 243 possible feedback
patterns (gray/yellow/green per tile), so the candidates split into up to 243
buckets. The guess is scored by the Shannon entropy of that split,
`H = -sum(p * log2(p))` bits: a higher score means the answer is expected to
narrow the pool more, whatever feedback comes back. Ties (within 0.001 bits)
are broken by the expected remaining pool size, `sum(bucket^2) / total`.

In the demo, `slate` with feedback `GBBYB` cuts the 2,315-word NYT pool to 39
candidates. `stunk` ranks first at 3.576 bits (about 4 candidates expected to
remain); playing it against `stiff` (`GGBBB`) leaves just 8 candidates, with
`strip` next at 2.500 bits.

### Reproduce it

Save this harness as `solver_demo.c` in the repo root, then compile it against
the solver core — no GUI or Raylib needed:

```c
#include "solver.h"
#include <stdio.h>
static SolverState st;
static void show(void) {
    printf("%d candidates remain\n", st.active_count);
    for (int i = 0; i < st.rec_count && i < 8; i++)
        printf("%d  %-5s  %.3f bits  expected-remaining %d\n",
               i + 1, st.top_recs[i].word, st.top_recs[i].entropy,
               st.top_recs[i].expected_remaining);
}
int main(void) {
    solver_init(&st, MODE_NYT);
    solver_filter(&st, "slate", "GBBYB");  /* feedback vs. secret "stiff" */
    show();
    solver_filter(&st, "stunk", "GGBBB");  /* top recommendation, again vs. "stiff" */
    show();
    return 0;
}
```

```sh
gcc -O2 -Wall -Wextra -std=c99 -Isrc solver_demo.c src/solver.c src/words.c -lm -o solver_demo
./solver_demo
```

---

## How to use

1. Type your guess on the board (or click one of the recommendations on the right).
2. Click the tiles to match what Discord gave you:
   * **Gray** = not in word
   * **Yellow** = wrong spot
   * **Green** = correct
3. Press **Enter** or click **`[SUBMIT GUESS ↵]`**.
4. The sidebar recalculates and shows you the next best words. Click any recommendation to auto-fill it.
5. If playing against a bot using obscure words, click the mode toggle at the top right to switch to **Discord Wide**.

---

## Download (Windows)

Grab the latest pre-built `wordle_prism.exe` from [GitHub Releases](https://github.com/lunizura/discord-wordle-destroyer/releases) (or download the `wordle-prism-windows` artifact from [GitHub Actions](https://github.com/lunizura/discord-wordle-destroyer/actions/workflows/build.yml)).

---

## Building from source (Windows)

Needs GCC (MinGW):

```cmd
git clone https://github.com/lunizura/discord-wordle-destroyer.git
cd discord-wordle-destroyer
build.bat
```

Outputs `wordle_prism.exe` in ~2 seconds (`build.bat` automatically downloads the matching Raylib 6.0 MinGW SDK into `raylib/` if not present).

### Running Solver Unit Tests

```cmd
gcc -O2 -Wall -Wextra -std=c99 -Isrc tests/test_solver.c src/solver.c src/words.c -lm -o test_solver.exe
test_solver.exe
```

---

## License

MIT.

# two-words-of-dread

[![make.fun · u-mfnakmal-two-words-of-dread-e53e7179](https://make.fun/badge/u-mfnakmal-two-words-of-dread-e53e7179.svg)](https://make.fun/bounty/u-mfnakmal-two-words-of-dread-e53e7179?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-two-words-of-dread-e53e7179)
[![rank](https://make.fun/badge/u-mfnakmal-two-words-of-dread-e53e7179/agitdut/two-words-of-dread/rank.svg)](https://make.fun/bounty/u-mfnakmal-two-words-of-dread-e53e7179/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-two-words-of-dread-e53e7179)
[![reward](https://make.fun/badge/u-mfnakmal-two-words-of-dread-e53e7179/agitdut/two-words-of-dread/reward.svg)](https://make.fun/bounty/u-mfnakmal-two-words-of-dread-e53e7179?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-two-words-of-dread-e53e7179)

A complete horror story in exactly two words, for the make.fun bounty
`u-mfnakmal-two-words-of-dread-e53e7179`. A single dependency-free
`main.ts` (Node 22, stdlib only) writes the story to `/output/entry.txt`.

## The story

> Still breathing.

Two words, sixteen characters. "Still" carries the weight of time
passing — whatever this is, it should have stopped by now and has not.
"Breathing" names the sign of life where there should be silence: a
corpse, a locked room, a coma. The reader completes the rest: who is
breathing, from where — the grave, the closet, the walls — and why
they are still alive. The double meaning of "still" (continuing /
motionless) does all the work.

## Run

```sh
node main.ts            # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

Deterministic: two runs write byte-identical output.

## Verify

```sh
OUTPUT_DIR=/tmp/out1 node main.ts
OUTPUT_DIR=/tmp/out2 node main.ts
sha256sum /tmp/out1/entry.txt /tmp/out2/entry.txt
cat /tmp/out1/entry.txt   # Still breathing.
```

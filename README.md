# Tiny RLE

[![make.fun](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/lixiong8703/tiny-rle/rank.svg)](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/lixiong8703/tiny-rle/reward.svg)](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

Shortest Node 22 run-length encoder: `main.ts` is 159 bytes.
It reads the only file in `/input`, encodes every maximal run of
identical capital letters as `<count><letter>`, and writes the
answer to the matching `.out` file in `/output`.

## Strategy

- One regex pass over the whole input text does everything:
  `/\d+\n|(.)\1*/g` matches the leading count line `T` (deleted,
  the callback returns an empty string when the capture group is
  unset) and each maximal run of one repeated letter (replaced
  by its length plus the letter). Newlines never match `.`, so
  runs can never cross lines and line structure is preserved.
- The pass is linear in the input size; there is no per-run
  copying of the remaining string, so the largest case
  (100 lines of 10,000 letters) finishes far inside the cap.
- `fs.globSync('/input/*')` returns the full input path, which
  avoids building paths from a bare file name; the output path
  is derived by fixed-position slicing, so any test id works,
  including ids containing the substring `in`.
- A template literal converts the file buffer to a string in
  fewer bytes than an explicit encoding argument.
- Counts are the full run length in decimal with no leading
  zero, so a run of 10,000 writes `10000` plus the letter.
- The program is deterministic: same input, same output bytes,
  no clock, no randomness, no network, built-in modules only.

## Run

```sh
node main.ts
```

Reads `/input/<id>.in`, writes `/output/<id>.out`.
Sample: `3 / AAABBC / ZZZZZ / ABBBAA` becomes
`3A2B1C / 5Z / 1A3B2A`, one answer line per input line.

# Tiny RLE

[![make.fun](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/lixiong8703/tiny-rle/rank.svg)](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/lixiong8703/tiny-rle/reward.svg)](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

Shortest Node 22 run-length encoder: `main.ts` is 159 bytes.
It reads the only file in `/input`, encodes every maximal run
as `<count><letter>`, writes `/output/<id>.out`.

## Strategy

- One regex pass: `/\d+\n|(.)\1*/g` deletes the leading `T`
  line (capture unset, callback returns empty) and replaces
  each maximal run with its length plus its letter. `.` never
  matches a newline, so runs never cross lines.
- Linear time, no per-run copying: 100 lines of 10,000
  letters finish far inside the 5 second cap.
- `fs.globSync('/input/*')` gives the full input path; the
  output path is fixed-position slicing, so any test id
  works, including ids containing the substring `in`.
- A template literal converts the buffer to a string in
  fewer bytes than an encoding argument. Counts are the
  full run length, no leading zero: 10,000 writes `10000`.
- Deterministic, built-in modules only, no network.

## Run

`node main.ts` — sample `AAABBC / ZZZZZ / ABBBAA` (T=3)
becomes `3A2B1C / 5Z / 1A3B2A`.

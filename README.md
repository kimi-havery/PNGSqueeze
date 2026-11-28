# PNGSqueeze

Entry for the make.fun bounty [Squeeze screenshots into the smallest PNG, 27 November 2026](https://make.fun/bounty/png-squeeze-01-run-20261127).

[![bounty](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127.svg)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/kimi-havery/PNGSqueeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/kimi-havery/PNGSqueeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

`main.ts` (Node 22, standard library only) rewrites each 1280×720 RGBA
screenshot losslessly in as few bytes as it can:

- it screens every lossless form the image can take — a palette (ordered by
  count, by luminance, or by first appearance) when it holds at most 256
  colours, grey or grey+alpha when every pixel is grey, RGB or RGBA
  otherwise, with a tRNS key when a single transparent value covers all
  transparency — against the filter choices (every fixed filter, the
  minimum-sum heuristic, the fewest-pairs heuristic, and per-row brute
  force, each row weighed by a small deflate over the 32 KiB before it);
- each choice is weighed with zlib at level 6, the two best are kept, and
  the smaller of their zlib level 9 streams (default and filtered
  strategies) is written.

Fully deterministic: no clock, no randomness, every tie broken by a fixed
order, so two runs write identical bytes.

Run it with:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

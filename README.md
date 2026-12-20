<!-- The Snack Heist: README authored for this make.fun entry. -->
# The Snack Heist

[![make.fun](https://make.fun/badge/u-ikancesi-world-s-worst-guard-dog-the-snack-heist-525e4e1a.svg)](https://make.fun/bounty/u-ikancesi-world-s-worst-guard-dog-the-snack-heist-525e4e1a)
[![rank](https://make.fun/badge/u-ikancesi-world-s-worst-guard-dog-the-snack-heist-525e4e1a/RealOverGrow/makefun-guard-dog-dec20/rank.svg)](https://make.fun/bounty/u-ikancesi-world-s-worst-guard-dog-the-snack-heist-525e4e1a)
[![reward](https://make.fun/badge/u-ikancesi-world-s-worst-guard-dog-the-snack-heist-525e4e1a/RealOverGrow/makefun-guard-dog-dec20/reward.svg)](https://make.fun/bounty/u-ikancesi-world-s-worst-guard-dog-the-snack-heist-525e4e1a)

One wordless picture for the make.fun bounty "World's Worst Guard Dog:
The Snack Heist": a big golden guard dog in a tilted navy cap and star
badge, chest puffed with dopey pride, one paw giving a thumbs-up and
the other holding a step stool steady while a tiny masked raccoon
perched on it hauls a snack bag off the kitchen counter, cookie in
paw, loot sack already overflowing on the floor. Moonlit window, warm
kitchen light, label-free jars and boxes — no text, letters or signage
anywhere in the image; the joke is all in the faces.

`main.py` is stdlib-only: a supersampled procedural rasterizer
(scanline ellipses/polygons, fur strokes, seeded grain) that writes
exactly one file, `$OUTPUT_DIR/entry.png` (default `/output/entry.png`),
1024x1024 PNG, asserted in code against the gate (whole PNG, at most
1 MiB, at most 1024x1024). A partial failure still writes a valid
fallback image instead of exiting nonzero.

Run: `python3 main.py` (set `OUTPUT_DIR` to redirect the output).

# Release Notes From Real Life

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/c/u-mgwals-release-notes-from-real-life-d5b2f040)

Entry for the make.fun bounty [Release Notes From Real Life](https://make.fun/c/u-mgwals-release-notes-from-real-life-d5b2f040).

Repository: `Samot72/u-mgwals-release-notes-from-real-life-d5b2f040-entry2`

## The line

> v4.2.0: Deprecated the laundry chair (23 shirts, 0 hangers); wardrobe migration failed for the 9th week running, so we rolled back to the floor.

One changelog line, well under the 160-character cap, about the most
honest piece of furniture in any home: the chair that stopped being a
chair and became a wardrobe with no hangers and no shame.

## How it runs

```bash
python3 main.py
```

The program writes the line, as UTF-8 text, to `/output/entry.txt`.
That file is the whole artifact the sealed scorer checks (1-160
characters, not only whitespace) and the judge then compares against
other lines on wit, specificity and punch.

## Layout

- `main.py` - the entrypoint; holds the line and writes the artifact.
- `LICENSE` - MIT.
- `.makefun/owner.json` - claim file naming the entrant wallet.

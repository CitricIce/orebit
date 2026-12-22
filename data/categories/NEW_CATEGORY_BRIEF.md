# Orebit: write NEW categories

Orebit is a daily word game: players get 45 seconds to type as many answers as they can for a category. Every category here is EASY: nearly anyone can name 10+ answers, and everyone can name at least 5. Every reasonable answer a real person might type must count.

Read `data/categories/README.md` (file format) and skim `data/categories/descriptions.txt` for style before writing. `$SCRATCH` below is any scratch folder outside the repo (given in your task).

## What to write
ONE new file, `data/categories/<file>.txt` (name given in your task), with one `=== <id>` section per category:

```
# <one-line description of this file>

=== things-white
title: Things that are white
prompt: Name as many things that are white as you can
starcore: <one answer, see below>
--- 1
Snow
...
--- 2
--- 3
--- 4
--- 5
```

- `--- 1` (Stone): 6 to 12 answers almost everyone thinks of first.
- `--- 2` very common, `--- 3` common, `--- 4` less common, `--- 5` deep cuts that are still fair.
- Aim for 150 to 300 answers per category. Breadth matters: list every sub-area first (objects, food, nature, animals, places, brands, characters...), then fill each one.
- Each line: `Display Name | alias | alias`. Aliases: plurals that don't just add s, US/UK spellings, short forms, common misspellings. Display names short (4 words max).
- Never let one alias belong to two answers. No answer that just restates the category.
- Loose-but-fair answers are fine; wrong ones are not.
- `starcore:` names one answer: a satisfying deep cut that roughly 5 to 10 players in a hundred would find in 45 seconds. Not something everyone says, not so obscure nobody gets it.

Also write `data/guesses/<id>.txt` for each category: 40 realistic guesses a player would type (lowercase, casual, a few typos and plurals).

## Check each category, fix until clean
`python3 scripts/build_categories.py --only <id> --out $SCRATCH/n-<id>.json`
`npx tsx scripts/check_guesses.ts --data $SCRATCH/n-<id>.json <id>`
No `warning:` lines, no MISS or WRONG.

## Rules
- Write ONLY your one category file and its guesses files. Edit no other file. No git, no `npm run build:data`, no `npm test`.
- Spend about 5 to 8 minutes per category. If short on time, finish fewer categories well rather than all thinly, and say which are unfinished.

## Reply
For each category: id, answer count, checker line, Starcore. Then one short paragraph on anything unsure.

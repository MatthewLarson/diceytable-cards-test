# Sevens, Twos & Tens — Card Data

A **test fixture** for DiceyTable's card-data pipeline (TCG/wargame Track A).

It ships card data only — no setup, no script, no capabilities:

```
diceytable.mod.json                              manifest
data/cardSchema.json                             the deck schema (fields, roles, filters,
                                                 columns, partitions, formats, stats,
                                                 layouts, counters)
assets/cards/sevens-twos-and-tens.cards.json     the card catalogue (52 cards)
```

The schema models a standard 52-card deck for *Sevens, Twos & Tens*, where 2 resets the
pile, 7 forces the next player lower, and 10 burns it. Those three ranks each get their own
**card layout**, matched first-match-wins, with an unconditional `Default` last — so the
four layouts partition the 52 cards 4 / 4 / 4 / 40.

Card **art is deliberately absent**, so the deck builder exercises its name-only placeholder
path rather than pointing at images that do not exist.

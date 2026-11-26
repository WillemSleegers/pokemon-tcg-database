# TODO

## Make the set files the record

This database is its own source of truth. pokemon-tcg-data, Limitless, TCGdex,
Bulbapedia and PokeAPI are sources used to build and improve it, not upstreams to
mirror. Right now the pipeline works the other way round: `fetch-set.mjs`
regenerates `data/sets/<CODE>.json` from scratch on every run, so anything that
isn't in a source has to live in a side-file to survive a re-fetch:

| Side-file | What it holds |
| --- | --- |
| `data/flavor-text/` | transcribed flavor text |
| `data/no-pokedex/`, `data/no-rarity/` | "this card genuinely prints no X" |
| `data/card-overrides/` | corrections to upstream errors |
| `data/no-limitless/`, `data/local-id-map/`, `data/set-meta/` | facts about cards or sets the sources don't cover |

The goal: the set file is the record, and a correction, a flavor text or an
intentionally empty field just lives on the card.

### Plan

1. **Non-destructive update mode in `fetch-set.mjs`.** Running it on a set that
   already exists reads the stored file first. Per card and field:
   - stored value present: keep it;
   - stored value empty, source has one: fill it in;
   - both present and they differ: keep the stored value, list the disagreement
     in the run's output for a decision. Never overwrite silently.
   - a card the source has but the file doesn't: add it (what
     `--fill-from-limitless` does today, which this generalizes).

   "Empty" needs an explicit encoding that's distinct from "not fetched yet" for
   fields where absence is meaningful (`rarity: "None"` already does this; a
   card that prints no Pokédex line would need the same).
2. **Fold `card-overrides/` into the set files** (30C, 30CCC, DLR) and remove the
   mechanism: `OVERRIDE_FORBIDDEN` and the override-application code.
3. **Flavor text is written straight into the set file.** `flavor-text-editor.mjs`
   and `save-flavor-text.mjs` write `flavorText` on the card, and
   `data/flavor-text/` goes away. Add-set skill step 3 (re-run fetch-set to merge
   the overlay) is dropped.
4. **Fold `no-pokedex/`, `no-rarity/`, `no-limitless/`** into the cards
   themselves, using the explicit "empty" encoding from step 1, and remove their
   checks from the fetch path.
5. **`local-id-map/` and `set-meta/`** stay import-time inputs for building a set
   the first time (they answer "which page is which card" and "what is this set"),
   or fold into the set file's own `set` block if a re-run no longer needs them.
6. **Docs.** Rewrite CLAUDE.md's "Sources", "card-overrides" and flavor-text
   sections and the add-set skill around import-then-update instead of
   regenerate.

Check after each step: every existing `data/sets/*.json` should come out
byte-identical when re-run through the new code, apart from the change that step
intends.

### Open now under the old model

- **DLR artists** come from pokemon-tcg-data until Limitless publishes
  illustrator credits. Re-fetch DLR (`node scripts/fetch-set.mjs me6 DLR`) once it
  does.
- **DLR flavor text** isn't done (0/141 upstream).

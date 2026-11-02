# Map start

How the original turns the seed typed on the free-game screen into the map seed, and the random generator that
all of map generation draws from. The engine reproduces these rules; the emulated values are pinned in its tests.

## The random generator

The generator keeps three 16-bit words. One step, with the words `a`, `b`, `c` and all arithmetic wrapping at 16 bits:
`t = (a + b) xor c`, then `c = c + b`, then `b = b xor c` (the new `c`), rotate `b` and `c` right by one bit, store `t` in `a`.
The state `1234 5678 9ABC` gives `F210 53A6 789A` after one step and `6D98 7060 4561` after six. In the original, sounds
that start while the clock runs also step the generator, so the main loop's sequence depends on when sounds play.

## The free-game seed

- **Screen form.** Four groups of four digits, each digit `1` to `8` (three bits, the digit minus 1). No other character is accepted.
- **Typed form to words.** The 16 digits are read as two 24-bit numbers, first digit highest. The digits `1234 5678 1234 5678`
  give the seed words `3905 0577 7739`. The engine accepts 16 digits or four groups separated by single spaces, and refuses
  anything else with its reason (empty, wrong length, a character outside `1` to `8`).
- **Words to screen.** The original's display does not undo the typing: it cuts four overlapping groups, so the typed and the
  shown groups of one seed differ. Whether the History Edition screen shows the same text is not checked against the running game.

## From the seed to the map

The original combines the seed words with the masks `5A5A`, `A5A5`, and `C3C3` by exclusive or to get the map seed:
the seed `1234 5678 9ABC` gives `486E F3DD 597F`. The map size value comes from the free-game setting. See [Map form](Map-form).

Source note: `docs/rules/map-start.md` in the repository.

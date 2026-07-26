# Snap! — head-to-head animal snap

A two-player Snap game for one tablet laid flat between you. Both players sit opposite each
other, so the top half of the board is upside-down on purpose. It works on a phone too.

Everything is in **`index.html`** — vanilla JS, CSS and inline SVG. No build step, no
dependencies, no network. Open the file and play.

## Playing

```
open index.html          # or drag it into any browser
# to play across devices on a phone/tablet:
python3 -m http.server 8000   # then browse to http://<your-ip>:8000
```

Two players, one screen, sitting opposite each other.

1. **Deal.** The player whose turn it is taps their **DEAL** button. A card flips face-up onto
   their own pile in the middle. The turn then passes to the other player, and there's a
   **2.5 second cooldown** before anyone can deal again — no machine-gun dealing.
2. **Snap.** As soon as both middle piles have a card, *either* player can hit **SNAP**.
   - Both top cards show the **same animal** → the snapper banks every card in both piles as
     one **set**.
   - They don't match → the **other** player banks them instead. Snap carefully.
3. **Banks.** Won sets stack in the two slots on your side of the board: the left one fills up
   with 5 sets, then the right one starts. Your set count is shown next to them.
4. **Next deal.** Whoever *lost* the pile deals next, so a lucky streak doesn't snowball.
5. **Winning.** When both decks run out, a short "Last chance!" window keeps SNAP live for one
   final pair, then the game ends. **Most sets wins**, and fireworks go off on the winner's
   side of the board. Either player can tap **Rematch**.

Roughly half of all deals produce a matching pair, so snaps come thick and fast.

The small speaker button in the middle mutes the sound effects. On a desktop browser you can
also play with the keyboard: `Q` / `A` deal and snap for the blue player, `P` / `L` for orange.

## Tweaking it

All the knobs are in one place, at the top of the `<script>` block in `index.html`:

```js
const CFG = {
  CARDS_PER_PLAYER: 15,   // cards in each player's deck
  MATCH_CHANCE: 0.5,      // how often a dealt card matches the opposing top card
  DEAL_COOLDOWN_MS: 2500, // enforced pause between deals
  BANK_SLOT_CAPACITY: 5,  // sets in the left bank before the right one starts filling
  LAST_CHANCE_MS: 4000    // snap window kept open after the final card is dealt
};
```

The ten animals live in the `ANIMALS` array (id plus the two card-background colours) and are
drawn as `<symbol>` sprites in the SVG block near the top of the file. To add an animal, draw a
new `<symbol id="a-yourAnimal" viewBox="0 0 100 100">` and add a matching entry to `ANIMALS`.

**How the snap rate is guaranteed:** a pre-shuffled deck can't hold a fixed snap rate, because
the order cards come out in depends on who snaps when. So a card's animal is decided at the
moment it's dealt — with `MATCH_CHANCE` it copies the opposing top card, otherwise it
deliberately picks a different one. It's invisible in play, exactly tunable, and it can't favour
either player, since each player only ever deals their own cards.

## Notes

- Card movement uses the FLIP technique, so cards fly smoothly between the deck, the middle and
  the banks even though they move between containers in the DOM.
- SNAP fires on `pointerdown` rather than `click`, so reaction times are fair, and a single
  phase flag means a simultaneous double-tap resolves exactly once.
- Honours `prefers-reduced-motion`: animations collapse and the fireworks are skipped.

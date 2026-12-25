# The 12 Spins of Christmas

A Christmas countdown with a twist: instead of opening a gift each day, the player spins a 60-slice prize wheel. There's one real spin a day for 12 days, plus unlimited practice spins.

Everything is in one HTML file. There is no build step, no server code and nothing to install.

## Getting started

**Try it locally:** download `index.html` and open it in a browser.

**Host it on GitHub Pages:**

1. Fork this repository, or create your own and upload `index.html`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, then choose the **main** branch and the **/ (root)** folder. Click **Save**.
4. After a minute or two, the site's address appears at the top of that page.

Any other static host works too, such as Netlify or Cloudflare Pages.

## How to play

### Spinning

Press and hold the **Spin** button, or the **SPIN** button in the middle of the wheel. The power meter rises and falls while you hold. Let go to spin: more power means a longer spin. On a keyboard, hold **Space** or **Enter**.

The plaque above the wheel always names the slice under the pointer. The speaker button in the top corner turns sound on and off.

### Two modes

Switch between them with the toggle at the top of the page.

| | Practice | Play |
|---|---|---|
| When | Any time | From the start date, one spin per day |
| Lands on | Any slice | Only slices that haven't been won yet |
| Counts? | No, nothing is saved | Yes. This is the only way to win prizes |
| Looks like | Green button, dashed prize cards | Red button, full prize cards and confetti |

The page always opens in Practice. A red dot on the **Play** button means a real spin is waiting.

### Play rules

- **One spin a day.** Each day unlocks at midnight, local time. Missed days carry over and are spun oldest first. Leftover spins stay available after the last day.
- **Each slice can only be won once.** Won slices are greyed out in Play. If the wheel stops on one, the card says "Already won!" and you spin again.
- **Re-spin** means no prize on that spin: you spin again straight away for the day's prize.
- **A perfect release wins a bonus spin.** Let go while the power meter is in the green zone in the middle, and you spin again for a second prize that day. It works once a day, and the bonus spin can't win another. Practice shows when you hit it, so you can work on your timing.
- **Lump of coal** means no prize that day, but every two lumps are traded in for a bonus prize (a "diamond").
- **Results are locked in when the wheel starts.** If the page is reloaded mid-spin, it reopens in Play with a **Reveal** button showing the same result.

Every prize won in Play goes into the **Prize vault**, along with the day it was won. The **12 gift tags** show each day as locked, ready or won. **What's on the wheel** lists every prize and how many of its slices are still to be won.

## Dad mode (parent controls)

**To open it:** press and hold the page title for about a second, then enter the PIN. It stays unlocked until you choose **Lock Dad mode** or reload the page.

**Redeeming prizes:** with Dad mode unlocked, tap **Done**. Each prize in the vault now has a **Mark redeemed** button. Tap it when the prize is handed over, and tap it again to undo a mistake. Lock Dad mode afterwards so only you can change these.

**Preview:** pick any day and see Play exactly as it will look then. This is useful for testing before the start date. Nothing in a preview is saved, and real spins aren't touched.

**Undo last spin:** takes back only the most recent real spin, after a confirmation that says which one. Its prize and redeemed tick are removed, every earlier spin stays, and the player can spin again. A bonus spin counts as its own spin, so undoing the whole day takes two undos. Dad mode locks afterwards. An undo can't be reversed.

**Erase all spins:** clears every spin and redeemed tick on this device, after a confirmation. This can't be undone.

## Customizing

All settings live in the `CONFIG` block near the top of the `<script>` in `index.html`.

| Setting | What it does |
|---|---|
| `startDate` | Day 1, as `YYYY-MM-DD` |
| `days` | How many days the game runs. The last one is labelled Christmas Day |
| `pin` | The Dad mode PIN |
| `seed` | Any number. It decides where each prize sits on the wheel |
| `coalForDiamond` | How many lumps of coal trade in for the diamond |
| `perfect` | Where the green zone starts and ends on the power meter. `[0.475, 0.525]` is the middle 5%. Wider is easier |
| `diamond` | The name, icon and note for the coal trade-in prize |
| `prizes` | The prize list (see below) |

Each prize in the list looks like this:

```js
{ id: 'movie', icon: '🎬', label: 'Movie', slots: 1, name: 'Movie night at home, your pick' }
```

| Field | Meaning |
|---|---|
| `id` | A unique key |
| `icon` | An emoji shown on the wheel and the prize card |
| `label` | Short text printed on the slice |
| `name` | The full name on the prize card and in the vault |
| `slots` | How many slices this prize gets. The wheel is designed for 60 in total |
| `note` | Optional. An extra line on the prize card |
| `kind` | Optional. `'cash'` prints the label in large lettering with no icon. `'again'` is a re-spin. `'coal'` counts toward the diamond. `'tease'` is a display-only gold slice: Practice can land on it, Play never does |
| `tier` | Optional. `'silver'` or `'bronze'` colours the slice and its prize card, to mark the top prizes |

> **Finish customizing before Day 1.** Saved spins point at slice positions. If you change `seed`, `prizes` or `tier` after spins have been made, past results change too.

## Good to know

- **Progress is saved in the browser** (`localStorage`) on the device that opens the page. Use the same device and browser every day. Private or incognito windows don't keep progress, and clearing site data erases it.
- **The PIN only keeps honest people out.** Anyone who views the page source can read the PIN and the prize list. Change the PIN from its default before you share the link.
- **Spins are random.** The wheel's layout is fixed by `seed`, but every result is a fresh random spin.
- **Reduced motion is respected.** If the device asks for less motion, there's no snow or confetti. The wheel still spins in full, since how hard you spin is part of the game.
- **Fonts** come from Google Fonts. Without a connection, the page falls back to system fonts.

## Built with

Plain HTML, CSS and JavaScript in a single file, with no libraries or dependencies.

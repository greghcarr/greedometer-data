# greedometer-data

The data behind the [G.R.E.E.D.O.M.E.T.E.R. 3000](https://greghcarr.github.io/greedometer/) ([site repo](https://github.com/greghcarr/greedometer)), a price tracker for the auction houses of **WoW Forever**.

Served by GitHub Pages at `https://greghcarr.github.io/greedometer-data/<file>.json`.

**This repo is generated. Don't edit it or open pull requests against it.** Each update replaces it with one fresh commit holding only the latest data, so there is no history here and it never grows. The full scan history lives in a private, append-only archive.

## Where it comes from

1. **DailyScan**, an addon written for this project, makes a full auction house scan in game whenever the auction house is opened, if its last scan is two hours old or more.
2. Every scan is kept in the archive, and nothing is ever deleted.
3. A few minutes after the game saves (on logout or /reload), a scheduled task archives any new scans and an export script turns the archive into the files below, covering the last 30 days.
4. The same task's publish script keeps only the rows, then commits and force-pushes them here.

Each auction house is tracked on its own: `Horde`, `Alliance` and `Neutral` (Booty Bay, Gadgetzan and the other goblin towns).

## Files

Every JSON file is `{"rows": [ ... ]}`. All prices are in **copper** (1 gold = 100 silver = 10,000 copper). Times are Unix seconds (UTC). `null` means not known or not listed.

### scans.json: one row per full scan

| Field | Meaning |
|---|---|
| `ah` | Horde, Alliance or Neutral |
| `scan_time` | when the scan ran |
| `local_time`, `date`, `hour`, `weekday` | the same moment in the server's local time |
| `api` | `replicate` (one-shot full scan) or `browse` (page-by-page full scan) |
| `auctions` | number of listings |
| `items` | number of different items |
| `for_sale` | every item in every stack, added up |
| `secs` | how long the scan took |
| `place` | the auction house it was made at |
| `ruleset` | realm ruleset (Normal so far) |
| `in_history` | inside the 30-day window that the history arrays cover |

### items.json: one row per auction house and item

| Field | Meaning |
|---|---|
| `key` | `"<ah>:<item_id>"` |
| `ah`, `item_id`, `name` | which auction house and item |
| `quality` | 0 poor, 1 common, 2 uncommon, 3 rare, 4 epic, 5 legendary |
| `item_level`, `required_level`, `class_id`, `subclass_id`, `stack_size` | item facts |
| `vendor_price` | what a vendor pays |
| `min`, `median`, `quantity`, `listings` | lowest buyout, median buyout, units for sale and listings at the item's latest scan |
| `listed_now` | whether it was in that auction house's latest scan |
| `last_seen` | when it was last listed |
| `first_min` | its first lowest price in the window |
| `change_pct` | change from the middle of its first 3 lowest prices to the middle of its last 3, so a one-scan spike doesn't count |
| `trend_note` | why it's left out of the biggest rise/drop lists (see below), or `null` |
| `scans_seen` | how many scans it appeared in |

`trend_note` values:

- `grey`: poor quality.
- `gap`: missing from one of the last 3 scans.
- `few`: in too few scans, or fewer than 5 for sale lately.
- `cheap`: started under 1 silver.

### history.json: one row per auction house and item

`key`, `ah`, `item_id`, plus three arrays: `min`, `median` and `quantity`. They hold one entry per in-window scan of that auction house, oldest first, with `null` when the item wasn't listed. Pair them with that auction house's `scans.json` rows where `in_history` is true, sorted by `scan_time`.

### tooltips.json: one row per item

`item_id`, plus `lines`: a list of the in-game tooltip lines after the item's name, as `[left, leftColor, right, rightColor]`. A color is `"rrggbb"`, and `""` means white.

### sales.json: what sold between scans

One row per auction house, item and pair of full scans less than 8 hours apart. Items that didn't change between two scans have no row.

| Field | Meaning |
|---|---|
| `key` | `"<ah>:<item_id>\|<scan_time>"` |
| `item_key` | `"<ah>:<item_id>"` |
| `since`, `scan_time` | the earlier and later scan |
| `sold` | units in listings that vanished before they could expire: bought, or occasionally cancelled. This makes it a lower-bound estimate. |
| `sold_copper` | those listings' buyouts added up |
| `gone` | every unit that vanished, for any reason |
| `listed` | new units that appeared |
| `time_left` | 1 if the time left was readable at both scans; 0 means sales weren't counted for this pair |

### updated.json: when this data was published

One row: `published`, when the publish script ran, and `latest_scan`, the newest scan in the data (both Unix seconds). The site's footer shows them.

### icons.json: item icons

| Field | Meaning |
|---|---|
| `img` | a list of base64 JPEGs |
| `items` | maps item ID to its index in `img` |
| `placeholder` | the index to use for items without an icon (-1 if none) |
| `about` | a short description |

The icons are from the game's own files, via [wago.tools](https://wago.tools).

## Use

The data is free to use. World of Warcraft names, item data and icons belong to Blizzard Entertainment, and this project is not affiliated with Blizzard Entertainment.

# Changelog

## 1.2.9 - 2026-12-12

**Path of Exile 2 1.0**
- Ready for the 1.0 league, Conquerors of Wraeclast: it's the league new
  installs start in.
- If you were on Forbidden Rites (or its hardcore one) and it's over, Loot Sense
  moves you to the new league by itself and tells you so. Standard and Hardcore
  stay as they are. You can still pick any league in Settings.
- Loot Sense's home page moved to github.com/Jetttyy777/LootSense (the old
  links still lead there).

**Your shop**
- Raise / lower / drop advice gives a price the way people list it: "drop it to
  10 div" instead of "drop it to ~5594ex".
- To-dos on the shop panel clear once you've done them: listings you just
  re-priced are read again first, and a listing is matched to its check even
  when the trade site adds up its repeated stats.
- No "raise" when every item the check found was a better one than yours.
- When the Divine moves 10% or more, the listings it affects get a raise or
  lower to-do instead of a banner.
- The shop panel no longer tells you to vendor an item because you fixed a
  typo in its price a few minutes after listing it. A quick fix isn't a price
  drop, a raise starts the count over, and the number of drops allowed follows
  what Loot Sense says the item is worth.
- Taking an item out of your shop and putting it back is no longer logged as a
  sale, and it keeps how long it has been listed.
- Items sold in chaos follow the chaos rate, not the divine rate: no more
  "raise it" because divines went up while chaos fell.
- The shop panel no longer mixes up your item with someone else's copy listed
  at the same price.
- A divine price rise no longer tells you to raise a price Loot Sense wasn't
  sure about, or one it priced only from better items.
- An item listed at Loot Sense's own price in divines is no longer told to
  lower when the divine rate moves.
- Price drops in another currency are judged at that day's rate, so a re-list
  no longer flips between "drop" and "no drop" as rates wobble.
- One "sold" line in your game log counts as one sale, not one per check, and a
  sale is still noticed when the trade site kept showing the item for a while.
- Switching league (or the move off an ended league) and back no longer
  forgets your shop: listings keep their first price and price drops, and sales
  made meanwhile are logged when you come back.
- A listing whose re-check found nothing to record is no longer re-priced
  every hour.
- Two listings with the same name are both kept up to date, each priced on its
  own rolls.
- After switching league, the shop panel and background re-pricing drop the
  old league's listings straight away.
- A listing the trade site keeps refusing waits an hour instead of being
  retried every 90 seconds and holding up your other listings.
- "Your items sell in ~Xh" counts only real sales, timed from the price they
  sold at; items you took down no longer stretch it.
- A price check from an old league no longer gives advice on the same item in
  a new league.
- Sale tracking follows the listings that really set your price, and no longer
  counts cheap items on other bases as your weapon's or waystone's market.
- Shops with more than 100 listings are watched in full.
- Sale re-checks that ran more than a day and a half late are skipped instead
  of counting as a day's result.
- An item that left your shop while Loot Sense was closed is judged by what
  the panel last said, not counted as taken down.
- Loot Sense needs two of your own listed items before it decides which shop
  is yours, and the shop panel says whose shop it watches.
- A chat message quoting Ange no longer counts as a sale.
- Waystones keep their tier in their name on the raise / lower lines.
- Before poe.ninja answers, the shop panel waits for live rates instead of
  giving advice at 400ex a divine.

**Fewer false alarms**
- Waiting for trade room is no longer counted as a background error.
- When the trade site drops the connection mid-request, Loot Sense tries once
  more instead of showing "Background: 1 error(s)" on the shop panel.
- When something goes wrong after you click a button, it's now written to
  errors.log like any other error (it used to vanish without a trace).

**Checks**
- If you check an item while Loot Sense is finishing an earlier check in the
  background, yours waits its turn and starts right after (the button and
  Ctrl+O used to do nothing).
- A check that falls back to a second search no longer runs past its time limit.
- An item you copy during a check is no longer lost when the app re-checks an
  earlier item on its own, and copying the same item twice checks it once.
- Copying while a background check finishes says "yours is next" on the
  overlay.
- An earlier check cut short by the trade limit is finished in the background
  10 seconds after your latest check ends, so your next copy isn't held up.
- Turning "Price items as soon as you press Ctrl+C" back on no longer prices
  whatever you copied while it was off.
- A price the trade limit cut short says so on the overlay and the main
  window, with when it re-checks, and gets no gold "worth keeping" flash.
- A check where the trade site answered only part of the search is marked low
  confidence, isn't saved as the item's price, finishes by itself, and says
  "Part of the search failed on the trade site", not "Trade limit reached".
- Before poe.ninja answers, a check is shown but not saved as the item's price.
- After an error or a trade-site block, the main window shows the item you
  copied and why it has no price, not the item before.
- Show details gives the same confidence as the price card.

**Trade limits**
- After a trade search that timed out, Loot Sense no longer loses count of the
  searches your browser made on the trade site at the same time, which could
  run you into a short trade ban.
- Two of Loot Sense's own checks answered at the same moment no longer both
  count your trade-site browsing, and searches sent while another was still out
  no longer hide it, so the limit meter stays true.
- Checks started at the same time no longer all take the last free trade
  search at once and earn a short trade ban.
- After a long play session, searches the trade site has already forgotten come
  off the six-hour count, so background re-pricing picks up again sooner.
- A PC clock that jumps back (time sync, waking from sleep) no longer blocks
  trade searches for up to an hour.
- When the trade site stops answering, a check stops after one search that
  gets no answer, instead of trying every search and waiting 30 seconds on each.
- Currency checks no longer wait up to a minute for the exchange limit: they
  price from poe.ninja and say the exchange wasn't read.
- If the trade-limit lock file can't be opened, trade requests no longer wait
  an extra 16 seconds each; the problem is noted in the error log.

**Prices**
- No more "Vendor it" when only one or two sellers list an item, even if they
  all ask under 10ex: it says to list at ~10ex and expect a wait.
- No more "Vendor it" when just one listing asks under your 10ex line and the
  rest ask at it or more: it says to list at ~10ex.
- A unique with only one other copy listed is priced a little under that copy,
  not at 10ex.
- Prices no longer round up a whole orb: 10.3 exalted reads 10, not 11, and a
  little over 1 chaos reads "1 Chaos" instead of switching to exalts.
- A check's three prices are shown in one currency ("95 / 110 / 140 Exalted"),
  not a mix like "2 Chaos / 110 Exalted / 3 Chaos".
- A stack of currency worth between whole divines shows its real price (14
  Chaos Orbs reads "14 Chaos", not "1 Divine"), and a currency item worth most
  of an exalt reads "1 Exalted", not "2 for 1 Exalted".
- A cheap better item only holds your price down when something as good has
  sat unsold at that price for days, whatever order the trade site listed them.
- A rare with less resistance in total no longer counts as a "better item"
  that holds your price down, and items with two or more resistances are
  compared on their total, the way the search finds them.
- A stat rolled twice (two "% increased Physical Damage" lines) is searched
  and compared on its total, the way the trade site shows it.
- A socketed rune that adds real value (a resistance or life rune) is part of
  the search, and a resistance rune on top of the same resistance is searched
  as the total of both.
- +1/+2/+3 to skill levels counts on gloves, crossbows and quivers too: a +3
  crossbow is no longer priced off plain ones.
- Spell crit, elemental damage and "Gain % of Damage as Extra" on staves,
  wands and foci, rarity on amulets, boots, gloves and helmets, Spirit on body
  armour and elemental damage with attacks on weapons are searched for.
- Weapons whose look-alikes were all on other bases keep looking on their own
  base instead of stopping early.
- Uniques: where better rolls sell for more, a well-rolled unique is priced
  against copies rolled like it, not the worst-rolled ones. When only
  worse-rolled copies are listed, their price is the least yours is worth.
- An item with only one seller is treated as one seller however many copies
  they list, and is listed at your 10ex line instead of at their price.
- A strong or +skills item with only two sellers is priced under their better
  items, never level with or above them.
- A couple of matching prices high up the list no longer set the price when
  several cheaper listings sit under them.
- A rare with one dearer seller who has a better item no longer shows that
  seller's price as the top of its range.
- The "patient" price no longer goes above copies as good as yours that have
  sat unsold for days.
- Magic jewels, rings and charms are compared with copies of any similar item
  level, not only their own level and up.
- Strong items get the fuller search they were meant to get.
- The "not vendoring" note names better copies only when there are some.
- Settings rounds your own rates properly (7.98 is 8, not 7) and shows
  today's rates in the boxes unless own rates are on.

**Reading items**
- Unidentified items the game copies as "Unidentified (Tier 2)" say "identify
  it first" instead of getting a price or "vendor it".
- White items with quality ("Superior Forked Spear") get a price again; the
  trade site used to refuse every search for them.
- Waystones that show "Monster Effectiveness" are searched on their pack size,
  revives and drop chance again, and are no longer compared only with
  waystones that share their danger affixes.
- Wands and foci with "+2 to Level of all Spell Skills" (of the Enchanter) are
  searched with that mod instead of without it.
- Uniques copied with plain Ctrl+C no longer show their flavour text as mods.
- Inscribed Ultimatums, Barya and tablets no longer show their trial details,
  help text, verse or "uses remaining" as mods.
- Catalysed rings and amulets read their quality properly instead of showing
  it as a mod.
- A magic item's base is read right when its name holds another base's name
  (Voltfang Talisman is not a Fang Talisman).
- Fractured and desecrated mods count when comparing your item with others.
- Jewels keep their small rolls (like 4% attack speed with bows) instead of
  being told to vendor.
- Mods with a damage range not worded "Adds..." (ally damage, thorns) are
  searched and compared on the middle of the range, not its low end.
- Text copied along with an item (the next chat line, someone's name) is no
  longer saved with the item.

**Loot filter**
- A white base the filter learned to hide is hidden only at the item levels
  you tested: a higher-level copy worth 10ex+ shows again.
- White bases with no implicit (Omen Sceptre, most staves, wands and body
  armours) can be learned as vendor items too.
- A stack of a cheap currency worth over 1ex is highlighted, like cheaper
  stacks already were.
- A broken item name from the price site can no longer break your filter.
- If prices load slowly at start, the filter is built a minute later instead
  of half an hour later, and the panel says plainly when the trade site's
  item list didn't load.
- If the filter file can't be saved (OneDrive or another program has it
  open), the panel says so, leaves no .tmp file behind and tries again.
- A pile of cheap currency from your stash no longer counts as a "valuable
  find" the filter hides.

**Windows and overlay**
- Right-click hides the overlay, and Ctrl+Shift+L shows or hides it. It no
  longer pops up when you type a capital letter with AltGr or after a stuck
  Ctrl or Shift, and it doesn't fade while you drag it.
- An overlay left on an unplugged monitor comes back on screen.
- At 125% or 150% display scaling the windows and the overlay fit the screen.
- The start-up window closes after a few seconds or on a click.
- Settings takes a decimal comma (9,5), points out a number it can't read
  instead of dropping it, and the gear button brings back a Settings window
  that's minimised or behind others.
- Removed the "Mute sounds" switch: Loot Sense makes no sounds.
- Refresh says what really happened: rates updated or not, shop checked or not.
- When the league list can't load at start, your league isn't called gone, and
  Settings tries the list again.

**Crashes and saved files**
- Typing "inf" or another odd number into Settings > Fade after no longer
  leaves every check stuck on "Checking the trade site...". The longest fade is
  now 10 minutes.
- A settings file with an absurdly long number in it no longer stops Loot Sense
  from starting, and one another program was holding for a moment at start no
  longer resets your league, exchange rates and overlay place.
- Settings, your shop list and the trade-limit count reach the disk before
  replacing the old copy, so a power cut right after a save can't wipe them.
- After a power cut cuts off the last line of a saved log, the next record is
  no longer lost with it, and one damaged character in the logs no longer stops
  sale tracking, the daily clean-up and the filter's learned hides.
- The check history no longer loses a check when your check and a background
  re-price finish together, and "last check" is always the item you copied.
- Installing a new version closes Loot Sense even when it runs from the zip,
  so the new version is the one that starts.
- If the settings file is locked (antivirus, OneDrive), Refresh and Settings
  still work and say the settings couldn't be saved.
- The file that tracks your checks no longer grows forever, so the shop panel
  stays quick over a long league, and old saved checks are cleaned up every
  day even when the app runs for weeks.
- The daily backup runs even when tidying old records fails, and no longer
  copies the same records twice when the file is busy.
- The filter's memory of valuable bases survives a crash during a save.
- When poe.ninja misses one group (like omens), their prices from up to 3
  hours ago are kept, and with your own rates on, a failed refresh no longer
  says the prices are fresh.

## 1.2.0 - 2026-09-28

**Easier to install**
- A proper installer: run LootSense-Setup, and Loot Sense is in your Start menu (and on your
  desktop if you like), uninstalls from Windows Settings, and updates by running the new setup.
- The portable zip is tidy too: the folder shows just **Loot Sense.exe**, a how-to and the
  license; the program's own files are in an "app" folder.

**Prices**
- Prices are shown in the currency sellers actually use for items like yours:
  whole Divines when similar items ask in Divines, Chaos just under a Divine,
  and Exalts only for smaller prices. No more "411 Exalted" next to listings
  asking 1 Divine.
- Exalt prices are rounded the way people list them (25, 40, 410 instead of
  23, 38, 411).
- One seller's high ask is no longer taken as the price when a cheaper copy
  has sat unsold: the item is listed at ~10ex and marked low confidence.
- When only two or three sellers list an item, the price never goes above
  the cheapest one that is as good as yours or better.
- Items with +skill levels are no longer priced at a couple of exalts: they're
  listed at ~10ex, or told to vendor when two copies as good are listed cheaper.

**Trade limits**
- When the trade site's per-minute limit kicks in, the check waits it out
  with a countdown instead of stopping.
- Searches are remembered for 15 minutes, so checking the same item again
  doesn't use up the limit, and a check the limit cut short is finished in
  the background.

**Everything else**
- A small "Support Loot Sense" link (Ko-fi) in the status bar, Settings and
  the tray menu, if you'd like to buy the author a coffee. Loot Sense stays
  free.
- If your league has ended, the status bar says so and points you to
  Settings to pick the new one.
- After this update, your listings are re-priced in the background once.

## 1.1.0 - 2026-09-25

A big round of fixes, most of them to prices.

**Prices**
- No more "Vendor it" when only one or two sellers list an item. You get a price instead, marked low confidence; if that comes out under 10ex, it says to list at ~10ex and expect a wait.
- A strong item whose closest listings are worse items (missing its best mods) is no longer told to vendor.
- Corrupted items copied with advanced descriptions (Ctrl+Alt+C) are now priced as corrupted.
- White and magic crafting bases are priced only off their own base, and waystones only off their own tier.
- Rings count their own resistance when finding comparable rings, belts are compared on their charm slots, and relics on relic stats.
- Prices shown in Divine no longer round up or down by as much as a third.
- Unidentified items say "Identify it first" instead of "Vendor it".
- When part of a search fails on the trade site's side, Loot Sense says so instead of pricing off half the market.

**Trade limits**
- Searches you make in your browser are tracked better, so Loot Sense no longer runs into the trade site's limit after a pause.
- Starting Loot Sense a second time brings up the one that's already open instead of running two copies.

**Your shop**
- Each listing's advice now comes from a check of that exact item (same item level and rolls), not from another copy with the same name.
- The panel shows when the next automatic re-check is.
- Changing league in Settings now switches the shop, the re-pricing and remembered checks too.
- Shops with over 100 listings no longer use up the trade limit.
- After this update, your listings are re-priced in the background once.

**Everything else**
- Loot Sense no longer gets stuck on "Checking…" after an error.
- An item copied while another is being checked is checked right after it.
- The loot filter is found and written in the right place when Documents is in OneDrive.
- The filter keeps updating with your own exchange rates turned on, and the panel says why when it can't update.
- Settings are saved safely; a damaged settings file no longer stops the app or resets everything.
- The Update button only ever opens this page.

## 1.0.0 - 2026-09-23

The first release.

- **Price check on Ctrl+C:** a small overlay shows the price in game (quick
  sale, the price to list at, and a patient price) or says to vendor it,
  with how sure it is.
- **Your shop:** checks your trade listings and tells you what to vendor,
  lower, raise or re-check.
- **Loot filter:** NeverSink's strict filter with live prices on top, rebuilt
  every 30 minutes.
- **Currency** priced at the in-game exchange rate.
- Stays inside the trade site's rate limits; reads only, never lists or buys.

<p align="center">
  <img src="docs/logo.png" width="96" alt="Loot Sense logo">
</p>

<h1 align="center">Loot Sense</h1>

<p align="center">
  A price checker for <b>Path of Exile 2</b>: copy an item, see what it's worth.<br>
  <a href="../../releases/latest"><b>Download the latest version</b></a>
  &nbsp;·&nbsp;
  <a href="https://jetttyy777.github.io/LootSense/"><b>Website</b></a>
  &nbsp;·&nbsp;
  <a href="https://ko-fi.com/jet777">Support it on Ko-fi</a>
  &nbsp;·&nbsp;
  <a href="https://discord.gg/UG6cBc8W6D">Join the Discord</a>
</p>

https://github.com/user-attachments/assets/59468fd2-7dde-42bc-8620-3bc01c5aefd8

> **No price checker is right 100% of the time.** What an item's worth in PoE2 depends on a lot: mods, rolls, bases, a
> thin or busy market. I keep making the pricing better, but treat it as a strong hint, not a promise.
>
> **Trade limits.** Grinding Gear Games sets the trade site's search limits, and they're the same for every tool.
> Loot Sense stays inside them and waits when they're full. It can't raise them, and when they change,
> checks can get slower or stop working.
>
> **My build is as good as I'm allowed to make it.** I'd love for it to read your character by itself, and I know how
> I'd do it, but GGG takes no new apps for that right now. So you show it your gear with Ctrl+C, and your gems and
> passives come from the build you save in Path of Building.
>
> **Use at your own risk.** Like every price checker, Loot Sense isn't approved by Grinding Gear Games. It never
> touches the game's program files or memory.

## What it does

Loot Sense doesn't just look a price up. It tells you what to do with the item:
**vendor it**, **list it at this**, or **wait for that**, in the currency people
actually trade it in.

- **Prices items on Ctrl+C.** A small card shows what an item is worth right in
  game: the price to list at, big, with a quick-sale and a patient price under it
  and how sure it is. Junk just says **Vendor it**. You can change the key
  in Settings, and what counts as junk too (under 10 exalted until you do).
- **Remembers what you checked.** Earlier today lists it in the window, newest
  first.
- **Watches your shop, if you want it to.** Turn shop watch on and it checks
  the listings it knows and tells you what to vendor, lower, raise or re-check, one
  row per item.
- **Makes your loot filter.** Pick how much junk you still want to see, and look
  at it before you save. Live prices are built in and updated every 30 minutes.
- **Helps you follow a build.** Pick your guide in the My build tab and it says
  what's still different on your character: gear, gems and passives. F3 shows it
  in game, and it moves to the guide's next stage as you level.
- **Reads your bag.** Press F5 with your bag open and every item gets a mark. Press
  it with the mouse on an item and it says wear it, keep it, sell it, vendor it,
  salvage it or identify it. It uses no trade searches.
- **Looks at your waystones.** Press F7 on one and it says run it, careful or skip
  it. Click the mods you can't run and it remembers them. No trade searches here
  either.
- **Knows currency.** Orbs, runes, essences and the like are priced at the
  in-game exchange rate.

<p align="center">
  <img src="docs/main-window.png" width="840" alt="The Loot Sense window: a ring worth 75 exalted, what was checked earlier today, and what to do with the items in your shop">
</p>

**Why isn't my stuff selling?** The shop panel, in 20 seconds:

https://github.com/user-attachments/assets/59742e1d-5ff0-4416-982a-fae196af8ae5

**What's my build missing?** The My build tab, in 25 seconds:

https://github.com/user-attachments/assets/ddbf73e8-f3a9-4c21-b07a-b04c3cfef8e8

## Install

1. Download **LootSense-Setup** from **[Releases](../../releases/latest)** and run it.
2. Windows may say *"Windows protected your PC"*. Click **More info → Run anyway**
   (Loot Sense isn't code-signed: signing certificates cost money).
3. Loot Sense starts when setup finishes. Next time, find it in the Start menu
   or on your desktop.

You only do this once. Once a new version has been out for a day, Loot Sense
installs it when you open the app, and your settings stay. Don't want to wait?
Click the gold arrow at the top. You can turn both off in Settings; without the
arrow it doesn't update itself either.

Coming from a version before 1.8.0, run the new setup once more by hand: it
closes Loot Sense, updates it and keeps your settings.

**Rather not install?** Download the **portable** zip instead, unzip it
anywhere and double-click **Loot Sense.exe**. The zip doesn't update itself: the
gold arrow opens the download page.

Closing the window keeps Loot Sense running in the tray (next to the clock).
Right-click the tray icon and choose **Exit** to quit.

## Using it

| In game | What happens |
|---|---|
| Hover an item, press **Ctrl+C** | The overlay prices it (it never takes focus from the game) |
| Keep pressing Ctrl+C through your stash | Up to three items wait in line and get checked one after the other |
| Press **Ctrl+Alt+C** on an item | Says what changes if you wear it (once you've picked a build) |
| **F5** with your bag open | Marks what's in it. Hold Alt for the why, F5 off the items puts the marks away |
| **F5** with the mouse on an item | Reads that item: wear it, sell it, keep it, vendor it, salvage it or identify it |
| **F7** with the mouse on a waystone | Run it, careful or skip it, with its loot and mods. Click a mod you can't run and it remembers |
| **F3** | What's still different from your build: gear, gems, passives |
| **Ctrl+Shift+L** | Shows or hides the overlay |
| **F6**, with the chat closed | Reloads the loot filter: types `/reloaditemfilter` in the game's chat for you |
| Right-click the overlay | Hides it |
| Drag the overlay | Moves it; it remembers where you put it |
| Click **open on trade site** on the overlay | Opens the search that price came from |
| Double-click the overlay | Opens the main window |

**Nothing shows in game?** Set the game to Windowed Fullscreen.

**Another language?** Loot Sense only reads the English game: set the game to
English in its options.

**Not in Conquerors of Wraeclast?** Pick your league in Settings.

**Another key for price checks:** Settings, **Price check key**. Then one press
of your key copies the item and prices it, and a plain Ctrl+C only copies.

**Your shop:** shop watch is off until you turn it on.

1. Press **Turn on** in the shop panel, or use the switch in Settings.
2. Press Ctrl+C on two different items you have listed, so Loot Sense knows
   which shop is yours. Pick ones with a price note that are among the cheapest
   of their kind.
3. The trade site doesn't show the app your whole shop, so press Ctrl+C once on
   your other listed items too.

From then on new ones come by themselves: when the app says to list an item and you
do it soon, it's in the list, mostly within half an hour. Something missing? Press
Ctrl+C on it in your shop.

While Loot Sense is open, it keeps checking the items in the list, a few at a
time. The bottom of the shop panel says whose shop it is. Wrong one? Press
**Clear list** and start again at step 2.

**My build:** download your guide's build file for the game's Build Planner (or
copy its Path of Building code), open the **My build** tab and pick it. Then
Ctrl+C each piece you wear and press **I'm wearing this**. For gems and passives,
import your character in Path of Building, save it, and pick it in the tab.
Nothing in this tab goes online.

**Loot filter:** set it up in the **Loot filter** tab and save it. The first time,
pick **LootSense** in the game: Options > Game > Item Filter. After that, press
**F6** in game with the chat closed.

By itself it shows less with every act, and less again as your map tiers go up.
Or pick one for all your maps: Fresh, Normal, Strict or Only money. The files live
in `Documents\My Games\Path of Exile 2`. Already following NeverSink's
**4-Very-Strict** on pathofexile.com? Then **LootSense-NeverSink** works too.

## FAQ

**Is it safe to use?**
Loot Sense reads your clipboard, the public trade site (the same way your
browser does) and, when you press F5, one picture of your screen. That picture
is read on your PC and never saved or sent. It never touches the game's program
files or memory, never logs in to your account, and never lists, buys or sells
anything. It stays inside the trade site's request limits, and it only searches
the trade site when you press a key or button, unless you turn shop watch on.
Four things reach the game, and all are yours to use or skip: the loot filter
files; F6, which types one chat command (`/reloaditemfilter`) when you press it;
F7 for waystones, and your own price check key if you set one, which each press
Ctrl+C once when you press them. The My build and Loot filter tabs also read files already on your
PC: your guide and the build you saved in Path of Building. The app reads the end of
the game's log on your PC too, for three things: your level-ups, the area you're in
and the shop's "Sold it!" lines for your own sales. The log itself is never sent. If
you share logs, the app may also look up the game's language in its settings file.

**Why do I have to press F5 every time?**
GGG only allows a tool to look at the screen once per key press. It
would be nicer if it kept up by itself, but I'm sticking to their rule. It reads
the English game on your main screen, and you can change the key or turn it off in
Settings.

**Why do some prices say "low confidence"?**
The market for that item is thin or all over the place. Treat the number as a
range and have a look on the trade site before selling cheap.

**It says I hit the trade limit.**
The trade site allows only a few searches a minute. Checking lots of items
quickly fills that up; Loot Sense waits it out and carries on.

**Does it work with Path of Exile 1?**
No, Path of Exile 2 only.

**Where are my settings? How do I uninstall?**
Everything Loot Sense remembers is in `C:\Users\<you>\.loot_sense`. If you
turn on the daily backup in Settings, the last 7 copies are also kept in
`OneDrive\LootSense backups` (or `Documents\LootSense backups`). To uninstall,
go to Windows **Settings → Apps → Installed apps → Loot Sense → Uninstall**
(for the portable version, delete its folder). Uninstalling keeps your
settings; to remove everything, also delete the `.loot_sense` folder and any
backups.

**What does it connect to?**
- **pathofexile2.com** and **pathofexile.com** (the trade site): the item you
  checked, to find what sells like it, and your account name, for your shop.
- **poe.ninja** and **poe2scout**: currency and unique prices for your league.
- **web.poecdn.com** (the game's own file server): what currency sold for on the
  in-game exchange, once an hour.
- **GitHub** (this page), to see if there's a new version when you open the app and
  every 4 hours, and to download it. Turn off *Tell me when a
  new version is out* in Settings to stop it.
- **My own server** (loot-sense-share.jetlabs.workers.dev): your price checks, how
  your shop does and the app's logs, only if you said yes to sharing or when you
  press **Wrong price?** or **Send my logs once**. **Delete what I sent** goes
  there too.

Each request names the app and its version. Apart from your account name on the
trade site and what you choose to share with me, nothing about you or your PC is
sent. No ads, no accounts. It only looks at copied text that is a Path
of Exile item; anything else you copy is ignored.

**Do you get anything from my PC?**
Only if you say yes. Loot Sense asks once if you want to help me fix wrong prices
and bugs. If you do, I get your price checks, how your shop does and the app's
logs. The logs also say when the app was running, how busy your PC was in a freeze
and if the game was in front, your Windows version, screen scaling, game language
and some of the app's settings. No account names, no chat,
no screenshots. It's all under a random number and gone after 60 days. In Settings
you can see everything that's sent, turn it off and delete what you sent. With
sharing off, only two buttons send me something, and only when you press them:
**Wrong price?** on a price card sends that one check, and **Send my logs once**
in Settings sends the last 3 days of logs and how your shop does.

**How do I know my download is the real one?**
Download only from this page. Each release lists a SHA-256 checksum: in
PowerShell, `Get-FileHash` on the file you downloaded (for example `Get-FileHash
LootSense-Setup-1.12.4.exe`) should print the same one. When Loot Sense updates
itself, it checks that too, and that the setup is signed with my own key. If
either is wrong, it doesn't run it.

**Is it free?**
Yes, completely: no ads, no premium version, no account. If it saves you some
currency and you'd like to say thanks, there's a Ko-fi link below.

## Support

Loot Sense is free and made in my spare time. If it's been useful, you can
buy me a coffee. It keeps the updates coming.

<a href="https://ko-fi.com/jet777"><img src="https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?logo=ko-fi&logoColor=white" alt="Support Loot Sense on Ko-fi"></a>

Found a bug or have an idea? [Open an issue](../../issues/new/choose), or come say it on
[my Discord](https://discord.gg/UG6cBc8W6D) (I'm @jeeettt777 there).

## License

Free to use. Please don't re-upload, sell or rebrand it. Share the link to this
page instead. See [LICENSE.txt](LICENSE.txt).

Not affiliated with or endorsed by Grinding Gear Games.

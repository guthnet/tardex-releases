# Tardex

A raid assistant for EFT. Tardex keeps track of your tasks, your hideout and the items worth keeping, and has a page for every item and round in the game. It follows along while you play by reading the game's log files, so a task you finish in raid is ticked off by the time you're back in the menu.

It only ever reads those log files, and it opens them in a way that never gets in the game's way. It doesn't touch game memory, network traffic or game files. Syncing with TarkovTracker.org is there if you want it.

![Tasks finishing from the game's logs](screenshots/logs-toasts.png)

## Highlights

- Tasks keep themselves up to date. Start, finish or fail one in game and Tardex has it moments later, transits taken mid-raid included. Finishing a task ticks off the ones before it, and if the next one is waiting on your level or a trader's loyalty, Tardex asks so you can set it in one click. Anything it changes can be undone.
- The In-Raid Overlay sits on top of everything, on a second monitor or in a corner of the game. It shows the map you loaded into, the objectives still open there and what to bring: keys, markers and items to plant.
- Counting loot after a raid takes seconds. Start typing, press Enter, and the item is counted as found in raid.
- The planner puts every active objective on one map and counts them per map, so you can pick the raid that gets the most done. Hide the tasks you're not doing today and the rest stays readable.
- Ballistics puts every round in the game on one chart, penetration against damage, with the armour classes drawn in.
- Gunsmith turns each weapon-building task into a shopping list, with a copy button beside every part for the flea market's search.
- The Wiki covers every item: prices, the best trader, when it unlocks on the flea market, where it spawns, and what crafts, barters, tasks and hideout levels use it. Alt+click an item anywhere in Tardex to slide its page out.
- Tardex knows what you can actually take. A locked task says what it's waiting on, whether that's an earlier task, a loyalty level or meeting the trader in the Tour.

<p>
  <img src="screenshots/raid-window.png" alt="In-Raid Overlay: objectives" width="260">
  <img src="screenshots/raid-window-items.png" alt="In-Raid Overlay: items" width="260">
  <img src="screenshots/raid-window-toast.png" alt="In-Raid Overlay: a task finished from the logs" width="260">
</p>

## Features

### Following the game

Tardex watches the game's log files. Tasks you start, finish or fail, the map you load into, and the start and end of each raid all come through without you doing anything. Each change pops up at the bottom of the window, and of the In-Raid Overlay, with OPEN to look at the task and an undo button. PvP and PvE are kept apart. If you played while Tardex was closed, **Settings → Game data → Sync logs** catches up.

The bell in the top bar keeps every notice from the current session. You can undo from there too, and since undoing an older change takes back everything after it, Tardex asks first. Clicking a notice opens **Settings → Event log**, your last 25 changes.

![Notifications](screenshots/notifications.png)

![Event log](screenshots/event-log.png)

### Home

Where you stand, on one screen: your profile and each trader's loyalty, prestige, a quick item search, the story chapters you've started, Gunsmith and stash progress, the items your hideout's next levels need, the Collector, where to raid next and the tasks you worked on last. Each tile opens its own screen.

![Home](screenshots/home.png)

### Raid

The play arrow in the top bar opens the Raid screen. It follows the map you load into (Night Factory counts as Factory, Ground Zero 21+ as Ground Zero) and shows only what matters there: what to bring, and the open objectives with a DONE button on each task to hand it in. A task spread over several maps leaves a map once its part there is done. Take a transit and its objective ticks itself; objectives that come after a transit wait until you've taken it.

The rest of the screen is the item list: REQUIRED for the tasks you've started and each station's next level, STOCKPILE for later. Sort by what's needed, name, count or type, and zoom the tiles. Untick LABELS and the pictures fill their tiles.

![Raid](screenshots/raid.png)

![Pictures only](screenshots/raid-pictures.png)

To count what you brought out, just type. The letters go to the search box without a click, the best match is outlined, **Enter** counts one found in raid and **Shift+Enter** takes one back. Everything counted this raid moves up to FOUND THIS RAID. Double-click and Ctrl+click work as well.

![Type to find](screenshots/raid-find.png)

Alt+click a task to slide out all of it, map and guide included, without leaving the raid.

![Task slide-out](screenshots/raid-task-peek.png)

The In-Raid Overlay is the same screen made small and kept on top. It switches between objectives and items, and has its own sort, tile size and text size. Switching to ITEMS puts the cursor straight in the search box.

<p>
  <img src="screenshots/raid-window-large-text.png" alt="In-Raid Overlay with bigger text" width="300">
</p>

### Tasks

Every task, for one trader or all of them, with your loyalty shown beside each trader. What you can take now is on the left and what you're doing is on the right. Pick a task to see its objectives on the map, the keys they need, the community wiki's guide, what the task needs and what it unlocks. REWARDS lists the experience, standing and skills, the items with their counts, and any trader offers or crafts it opens.

Tick the last objective and the task completes. The tasks it opens become available and start once you accept them in game. If the next one needs a higher level or more loyalty, a notice says so with SET to update it on the spot. Turn SPLIT off to see everything in one list, filtered by state.

![Tasks](screenshots/tasks.png)

Only tasks the game would really offer you count as available. A locked one says what it's waiting on: an earlier task, a loyalty level, meeting the trader in the Tour, a number of that trader's tasks, or something the game opens by itself.

![Locked tasks](screenshots/tasks-locked.png)

The planner shows every objective from your active tasks on one map, with extracts and transits, and counts what's open on each map. Click a pin to find its objective in the list, or click an objective to find its pin. Untick a task to take its pins off the map, or hide them all and tick only the ones for this raid. The map drags and zooms like the Maps tab.

![Map planner](screenshots/planner.png)

### Ballistics

Every round on one chart, damage along the bottom and penetration up the side, with a line where each armour class starts. Pick calibers to compare them in their own colours, or search for a weapon to see only what it fires. CAN BUY NOW narrows it to rounds you can get right now from your traders or the flea market. Pick a boss as the target to see their head and thorax health on the chart.

Clicking a round shows how many hits it takes to drop the target, how it does against each armour class, its stats, who sells it and the weapons it's chambered in. Drag a box to zoom, double-click to see everything again.

![Ballistics](screenshots/ballistics.png)

The table lists the same rounds. Every column sorts, so one click on PEN shows the best penetrators in the game.

![Ballistics table](screenshots/ballistics-table.png)

### Gunsmith

Every weapon-building task in the order the game hands them out: the weapon, the specifications it has to meet, the parts it must have, and the community wiki's build with who sells each part. The clipboard button copies a part's name, ready to paste into the flea market. DONE marks the task complete.

![Gunsmith](screenshots/gunsmith.png)

### Campaign

Every story chapter, from the Tour to The Ticket, as a line of steps with the community wiki's guide for the one you're on. Click a step to tick it and everything before it. Branches that only some players take have NOT MY PATH, and the Tour steps that meet a trader open that trader's tasks.

![Campaign](screenshots/campaign.png)

### Stash

Every item a task or hideout level still needs, how many, and whether it has to be found in raid. Pick one to see what it's for. Your counts here are the ones the rest of Tardex uses.

![Stash](screenshots/stash.png)

### Hideout

Every station with its level (WORKBENCH III). Pick one to see what the next level needs: the items, with your counts, and which stations or skills have to come first. The − and + beside each item change your count without leaving the screen.

![Hideout](screenshots/hideout.png)

### Collector

Every item the Collector task takes, checked against the same counts, so you can see what's still missing.

![Collector](screenshots/collector.png)

### Prestige

New Beginning's objectives for each prestige level, with ticks and counts. There's also a guide to every figurine: which hand-ins take it and where it spawns on each map. Search by name or by place ("dorms", "D-2", "Killa"), and filter by category and map.

![Prestige](screenshots/prestige.png)

### Maps

Every map in full colour, with roads, buildings, locked rooms and stairs each drawn in their own way and place names on top. Extracts and transits are marked with their names, and each can be turned off. Drag to move and scroll to zoom. Buildings with floors, like Interchange's mall, show each floor on its own.

![Customs](screenshots/maps.png)

![Interchange, 2nd floor](screenshots/maps-floor.png)

The Lab is there too, with its second level and technical floor.

![The Lab](screenshots/maps-lab.png)

For cache runs, turn on CACHES to see every buried barrel and ground cache, on the Maps tab and in the planner.

![Woods with caches](screenshots/maps-caches.png)

### Wiki

Every item in the game. Search, browse by category and sort by value. An item's page has its prices, the best trader to sell to, the level it unlocks on the flea market (FLEA 25), what tasks and hideout levels need it, and where to find it: the containers it turns up in, spots on each map, bosses that usually carry it and tasks that reward it. Keys show what they open and what's behind the door.

![Wiki](screenshots/wiki.png)

Crafts and barters work both ways: how to make or trade for the item, and what it goes into. Click any picture to open that item.

![Crafts and barters](screenshots/wiki-crafts.png)

Alt+click an item anywhere in Tardex to slide out its page over the screen you're on. Click off it to put it away.

![Wiki slide-out](screenshots/wiki-peek.png)

### Settings

Profiles for PvP, PvE and seasons, themes, text size for the main window and the overlay, TarkovTracker sync, the event log, game data and the game logs.

Shift+C completes the task you have open. Mouse buttons 4 and 5, or Alt+Left and Alt+Right, go back and forward, closing any slide-out first. Shortcuts only work while Tardex is in front and you're not typing in a box. **Settings → Keyboard** lists them all.

![Settings](screenshots/settings.png)

## Install

1. Download **GuthNet.Tardex-win-Setup.exe** from the [latest release](https://github.com/guthnet/tardex-releases/releases/latest).
2. Run it. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. Tardex isn't code-signed.
3. Tardex opens once it's installed. After that, find it under **Start → GuthNet → Tardex**.

You'll need Windows 10 or 11 (64-bit). Tardex finds the game through the launcher or Steam; if it can't, pick the game folder in **Settings → Game data**.

## Portable

Download **GuthNet.Tardex-win-Portable.zip**, unzip it anywhere and run **Tardex.exe**.

## Uninstall

Go to **Settings → Apps → Installed apps** in Windows, find **Tardex** and click **Uninstall**.

Game data and maps from [tarkov.dev](https://tarkov.dev). Item notes, containers, key details, task guides, the story chapters and armour ratings from the EFT wiki. Not affiliated with or endorsed by Battlestate Games.

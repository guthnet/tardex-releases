# Tardex

A raid assistant for EFT: your tasks, hideout and the items to keep, plus every item in the game, kept up to date from the game's log files while you play.

Tardex only reads the game's log files, with sharing that never blocks the game. It never touches game memory, network traffic or game files. TarkovTracker.org sync is optional.

![Tasks finishing from the game's logs](screenshots/logs-toasts.png)

## Highlights

- **Tasks update themselves.** Start, finish or fail a task in game and Tardex has it a moment later, read from the game's own log files, and so are transits taken mid-raid. Finishing a task ticks off the ones before it, and if the next one waits on your level or a trader's loyalty, Tardex asks so you can set it in one click. Every change comes with an undo.
- **An In-Raid Overlay**, always on top, for a second monitor or a corner of the game: the map you loaded into, its open objectives, what to bring (keys, markers, items to plant), and a DONE button to hand a task in. Its text can be made bigger on its own, so it reads at a glance mid-raid.
- **Count your loot in seconds.** After a raid, just start typing: "bake", Enter, and one Bakeezy is counted found in raid. No clicking around, no scrolling. What you counted this raid stays on top. Sort by what's needed, name or kind, and zoom the tiles or turn the names off for bigger pictures.
- **Gunsmith shopping lists.** Every weapon-building task with its specifications, the parts it must carry and a full build, with who sells each part. Click the clipboard beside a part and paste it straight into the flea market's search.
- **Every objective on the map.** Tasks pinned on full-colour maps, and a planner that counts open objectives per map so you can pick the raid that gets the most done. Multi-map tasks drop off a map once its part is done.
- **Knows what you can actually take.** Loyalty levels, Tour trader meetings, earlier tasks: a locked task says exactly what it's waiting on. Each task shows the keys it needs, its rewards and the tasks it opens.
- **A complete item wiki.** Prices, the best trader, the level an item unlocks on the flea market (FLEA 25), where it spawns, crafts, barters and what it's needed for. Alt+click any item anywhere in Tardex to slide its page out.
- **Notices you won't miss.** When the logs finish a task, a notice slides up at the bottom of the window, and of the overlay too, with OPEN and undo. The bell keeps every one from this session, and Settings' event log lists your last 25 changes to step back to.
- **The story, step by step.** Every campaign chapter with the community wiki's guide for the step you're on, and the chapters you've started on Home.
- **Made to be comfortable.** Bigger text for the main window and the overlay, zoomable item tiles, and mouse buttons 4 and 5 for back and forward.

<p>
  <img src="screenshots/raid-window.png" alt="In-Raid Overlay: objectives" width="260">
  <img src="screenshots/raid-window-items.png" alt="In-Raid Overlay: items" width="260">
  <img src="screenshots/raid-window-toast.png" alt="In-Raid Overlay: a task finished from the logs" width="260">
</p>

## Features

### Updates itself while you play

Tardex watches the game's log files. Tasks you start, finish or fail, the map you load into, and when a raid starts or ends all show up without you touching anything. Each change slides up a short notice at the bottom of the window (and of the In-Raid Overlay) saying what happened, with OPEN to slide out the task and an undo button. PvP and PvE are kept apart. Played while Tardex was closed? **Settings → Game data → Sync logs** catches up.

Missed a notice? The bell in the top bar keeps every one from this session, with a count of the new ones. Undo works from there too; undoing an older change also takes back everything after it, so Tardex asks first. Click a notice to open **Settings → Event log**, your last 25 changes, each with undo back to it.

![Notifications](screenshots/notifications.png)

![Event log](screenshots/event-log.png)

### Home

One screen for where you stand: your profile and each trader's loyalty level, prestige, a quick item look-up, every story chapter you've started with the step you're on, Gunsmith and stash progress, the hideout with every item its stations' next levels take (each item once, with how many in all; hover for which station), the Collector, where to raid next and the tasks you moved last. Every tile opens its own screen.

![Home](screenshots/home.png)

### Raid

Opened from the play arrow in the top bar. It follows the map you load into (Night Factory counts as Factory, Ground Zero 21+ as Ground Zero) and lists only what matters there: what to bring to plant, mark or unlock, and the open objectives, each task with DONE to hand it in. A task spread over several maps leaves a map once its part there is done. Take a transit and its objective ticks itself, and the raid view moves to the map you arrive on; objectives after a transit wait until you've taken it.

The rest of the screen is ITEMS: every item you still need, REQUIRED for the tasks you've started and each station's next level, STOCKPILE for later. Sort them by what's needed, A–Z, the most needed or type, zoom the tiles with − and +, and untick LABELS to let each picture fill its tile.

![Pictures only](screenshots/raid-pictures.png)

![Raid](screenshots/raid.png)

To count what you brought out, just type: the letters go to the find box with no click, the best match is outlined, **Enter** counts one found in raid and **Shift+Enter** takes one back. What you counted this raid moves to FOUND THIS RAID at the top. Double-click and Ctrl+click work too.

![Type to find](screenshots/raid-find.png)

Alt+click a task to slide out the whole of it, map and guide included, without leaving the raid.

![Task slide-out](screenshots/raid-task-peek.png)

The In-Raid Overlay is the same thing, small and always on top, switching between objectives and items, with its own sort, tile size and text size. Switching to ITEMS puts the cursor in the find box, so counting after a raid is type, Enter, done.

<p>
  <img src="screenshots/raid-window-large-text.png" alt="In-Raid Overlay with bigger text" width="300">
</p>

### Tasks

Every task, for one trader or all of them, with your loyalty to each trader beside its name (PRAPOR II): what you can take now on the left, what you're doing on the right. Pick one to see its objectives pinned on the map, ticks and counts, the keys they need, the community wiki's guide, what it needs and what it unlocks, including the tasks it counts towards ("counts towards 3 Ragman LL2 tasks"). REWARDS lists the experience, standing and skills in a line, the items as pictures with how many, and the trader offers and crafts it opens.

Tick the last objective and the task completes; the tasks it opens show as available, and start when you accept them in game. If the next one needs a higher PMC level or loyalty, a notice says so with SET to update it there and then. Finishing a task also finishes the ones before it. Turn SPLIT off for one list with a chip per state, and click a column header to sort.

![Tasks](screenshots/tasks.png)

Only tasks the game would really offer you count as available. A locked task says what it's waiting on: an earlier task, a loyalty level, meeting the trader in the Tour, a number of that trader's tasks done, or something the game opens itself.

![Locked tasks](screenshots/tasks-locked.png)

The planner puts every open objective on a map at once, and counts them per map, so you can pick the raid that gets the most done.

![Map planner](screenshots/planner.png)

### Gunsmith

Every weapon-building task in the order the game hands them out: the weapon, the specifications it has to meet, the parts it must carry, and the community wiki's build with who sells each part. The clipboard button copies a part's name, ready to paste into the flea market's search. DONE marks the task completed.

![Gunsmith](screenshots/gunsmith.png)

### Campaign

Every story chapter, Tour to The Ticket, as one line of steps with the community wiki's guide beside the one you're on. Click a step to tick it and everything before it; DONE moves you on. Branches only some players take have NOT MY PATH, and the Tour steps that meet a trader open that trader's tasks.

![Campaign](screenshots/campaign.png)

### Stash

Every item a task or hideout level still needs, how many, and whether it must be found in raid. Pick one to see exactly what it's for. Keep your counts here and the rest of the app uses them. Zoom and labels are kept per screen, so Stash and Collector can each have their own.

![Stash](screenshots/stash.png)

### Hideout

Every station, with its in-game icon and level (WORKBENCH III). Pick one to see what each level needs: items with counts from your stash, and which stations or skills come first. − and + beside each item count what you've obtained without leaving the screen.

![Hideout](screenshots/hideout.png)

### Collector

Every item the Collector task takes, against the same stash counts, so you know what's still missing.

![Collector](screenshots/collector.png)

### Prestige

New Beginning's objectives for each prestige level, with ticks and counts. There's also a guide to every figurine: which hand-ins take it and where it spawns, by map, from the community wiki. Search by name or by place ("dorms", "D-2", "Killa"), and filter by category and map.

![Prestige](screenshots/prestige.png)

### Maps

Every map in full colour: paved roads, dirt tracks, rail, fences, trees, rock, water, buildings, locked rooms and stairs each have their own look, with place names on top. Drag to move, scroll to zoom. Buildings with floors, like Interchange's mall, show each floor on its own.

![Customs](screenshots/maps.png)

![Interchange, 2nd floor](screenshots/maps-floor.png)

Turn on CACHES for cache runs: every buried barrel and ground cache on the map, on the Maps tab and in the planner.

![Woods with caches](screenshots/maps-caches.png)

### Wiki

Every item in the game. Search, browse by category and sort by value. An item's page shows its prices, the best trader to sell to, and the PMC level it unlocks on the flea market (FLEA 25); what tasks and hideout levels need it; and where to find it: the containers it turns up in, spots by map, bosses that usually carry it and tasks that reward it. Keys show what they unlock and what's behind the door.

![Wiki](screenshots/wiki.png)

Crafts and barters show both ways: how to make or trade for the item, and what it goes into. Hover a picture for its name; click it to open that item.

![Crafts and barters](screenshots/wiki-crafts.png)

Alt+click any item anywhere in Tardex to slide out its Wiki page over the screen you're on. Click off it to put it away.

![Wiki slide-out](screenshots/wiki-peek.png)

### Settings and release notes

Profiles for PvP, PvE and seasons, themes and text size, TarkovTracker sync, the event log, game data and the game logs. After an update, What's New shows what changed; every version's notes are under **Settings → About → Release notes**.

Keyboard and mouse: Shift+C completes the task you have open; on the raid view, type to find an item, Enter to count it, Shift+Enter to take one back. Mouse buttons 4 and 5, or Alt+Left and Alt+Right, go back and forward; back closes a slide-out first. Shortcuts only work while Tardex is the window in front, and never while you're typing in a box. **Settings → Keyboard** lists them all.

![Settings](screenshots/settings.png)

## Install

1. Download **GuthNet.Tardex-win-Setup.exe** from the [latest release](https://github.com/guthnet/tardex-releases/releases/latest).
2. Run it. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. Tardex isn't officially code-signed.
3. Tardex will launch after installation. You can launch it from **Start → GuthNet → Tardex**.

Needs Windows 10 or 11 (64-bit). Tardex finds the game folder through the launcher or Steam; if it can't, choose it in **Settings → Game data**.

Tardex updates itself. It checks for a new version as it starts and installs it before opening; if one comes out while Tardex is open, a bar at the top offers to restart into it.

## Portable

Download **GuthNet.Tardex-win-Portable.zip**, unzip it anywhere and run **Tardex.exe**.

## Uninstall

**Settings → Apps → Installed apps**, find **Tardex**, click **Uninstall**.

Game data from [tarkov.dev](https://tarkov.dev). Item notes, containers, key details and task guides from the EFT wiki. Not affiliated with or endorsed by Battlestate Games.

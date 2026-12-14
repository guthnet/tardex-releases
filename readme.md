# Tardex

A raid assistant for EFT: your tasks, hideout and the items to keep, plus every item in the game, kept up to date from the game's log files.

Tardex only reads the game's log files, with sharing that never blocks the game. It never touches game memory, network traffic or game files. TarkovTracker.org sync is optional.

![Home](screenshots/home.png)

## Features

### Updates itself while you play

Tardex watches the game's log files. Tasks you start, finish or fail, the map you load into, and when a raid starts or ends all show up without you touching anything, each with a notice you can undo. PvP and PvE are kept apart.

### Home

One screen for where you stand: your profile, a quick item look-up, the tasks you moved last, where to raid next, hideout and stash progress, the Collector, prestige, and each trader's loyalty level. Every tile opens its own screen.

### Stash

Every item a task or hideout level still needs, how many, and whether it must be found in raid. Pick one to see exactly what it's for. Keep your counts here and the rest of the app uses them.

![Stash](screenshots/stash.png)

### Hideout

Every station, with its in-game icon and level. Pick one to see what each level needs: items with counts from your stash, and which stations or skills come first.

![Hideout](screenshots/hideout.png)

### Tasks

Every task, for one trader or all of them: what you can take now on the left, what you're doing on the right. Pick one to see its objectives pinned on the map, ticks and counts, the community wiki's guide, what it needs and what it unlocks.

Tick the last objective and the task completes; its follow-ups start by themselves (Settings → Tasks turns that off). Finishing a task also finishes the ones before it. Turn SPLIT off for one list with a chip per state, and click a column header to sort.

![Tasks](screenshots/tasks.png)

Only tasks the game would really offer you count as available. A locked task says what it's waiting on: an earlier task, a loyalty level, meeting the trader in the Tour, a number of that trader's tasks done, or something the game opens itself.

![Locked tasks](screenshots/tasks-locked.png)

The planner puts every open objective on a map at once, and counts them per map, so you can pick the raid that gets the most done.

![Map planner](screenshots/planner.png)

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

### Wiki

Every item in the game. Search, browse by category and sort by value. An item's page shows its prices and the best trader to sell to, what tasks and hideout levels need it, and where to find it: the containers it turns up in, spots by map, bosses that usually carry it and tasks that reward it. Keys show what they unlock and what's behind the door.

![Wiki](screenshots/wiki.png)

Crafts and barters show both ways: how to make or trade for the item, and what it goes into. Hover a picture for its name; click it to open that item.

![Crafts and barters](screenshots/wiki-crafts.png)

Alt+click any item anywhere in Tardex to slide out its Wiki page over the screen you're on. Click off it to put it away.

![Wiki slide-out](screenshots/wiki-peek.png)

### Raid

Opened from the reticle in the top bar. It follows the map you load into and lists only what matters there: what to bring to plant, mark or unlock, and the open objectives, each task with a COMPLETE button to hand it in.

The rest of the screen is "Found anything?": every item you still need, REQUIRED for the tasks you've started and each station's next level, STOCKPILE for later. Double-click an item to count one found in raid, Ctrl+click to take one back, and hover it to see what it's for.

![Raid](screenshots/raid.png)

Alt+click a task to slide out the whole of it, map and guide included, without leaving the raid.

![Task slide-out](screenshots/raid-task-peek.png)

It pops out into a small always-on-top window for a second monitor, switching between objectives and items.

<p>
  <img src="screenshots/raid-window.png" alt="Raid window: objectives" width="300">
  <img src="screenshots/raid-window-items.png" alt="Raid window: items" width="300">
</p>

### Settings and release notes

Profiles for PvP, PvE and seasons, themes, task options, TarkovTracker sync, game data and the game logs (Sync logs catches up on raids played while Tardex was closed). After an update, What's New shows what changed; every version's notes are under **Settings → About → Release notes**.

Keyboard: Shift+C completes the task you have open (in the task slide-out, or picked on the Tasks screen). Shortcuts only work while Tardex is the window in front, and never while you're typing in a box. **Settings → Keyboard** lists them.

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

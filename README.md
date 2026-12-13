# CSM Mission Framework

A mission framework addon for **ArmA Reforger**. It adds an After Action Report, respawn and teleport systems, realism rules for players, safezones and Game Master tools for running operations on a dedicated server.

Most features are configured server-side in `$profile:CSMY/CSMY_Settings.json`, where each feature has its own section. A feature uses its built-in defaults if its section is missing.

---

## After Action Report

A paged debrief that players open from an in-world **debrief action object**. Each tracker below adds its own page.

| Feature | What it does |
|---|---|
| **Poppadom** | Looting a dead enemy has a 50% chance of setting off a booby trap. A click sounds, a live grenade drops and then explodes. Meleeing an unconscious enemy can also trigger it. Each body rolls only once, and the explosion is credited to the player who triggered it. The report lists how many traps each player set off. |
| **War Crimes** | Counts civilians killed and wounded by each player, separately. A wounded civilian who later dies counts only as a kill. |
| **Friendly Fire** | Counts teammates killed and wounded by each player, using the same killed/wounded split. A player who bleeds out is credited to whoever wounded them. Game Masters and GM-controlled units are excluded. |
| **Attrition** | Total player deaths, how many different players died, and a top-deaths list. |

---

## Respawn & Teleport

| Feature | What it does |
|---|---|
| **Wave Respawn** | Players respawn together in waves instead of one at a time, and respawn automatically without pressing Space. |
| **Beacon Teleport** | Players can teleport to deployed backpack radio beacons. Beacons are for teleporting only, not respawn points. Teleport opens for 1 minute in every 10 minutes, and a telephone rings at the action object while it's open, but only while a radio of the matching faction is deployed. |
| **Death Screen** | When a player dies, a full-screen "KILLED IN ACTION" screen fades in for a few seconds. It shows:<br>• the cause of death, or "Blood loss" if they bled out<br>• the injuries they took that life, worst first, by body part and severity<br>• a random quote<br><br>The title, quotes, timings and opacity can all be changed in the settings. |

---

## Unconscious Players

| Feature | What it does |
|---|---|
| **Unconscious Restrictions** | While unconscious, players can't use the pause-menu **Respawn** or **Leave Faction** options, talk on direct VON, or type in chat. |
| **Keep Weapon When Unconscious** | Players keep their weapons when they go unconscious instead of dropping them. Weapons dropped in the first few seconds are put back in their slot. After that, other players can loot them normally. AI still drop their weapons by default. |

---

## Player Experience

| Feature | What it does |
|---|---|
| **reHUD** | Hides the HUD magazine counter and magazine bar. |
| **Third-Person Restriction** | Third person view only for pilots, copilots, drivers and commanders. Gunners and infantry are kept in first person. |
| **Equipment Break** | A dying player's radios and binoculars may break. A broken item stays on the body, and whoever picks it up is told it's "broken beyond repair" before it is removed. |
| **Weapon Slot Restriction** | The second primary weapon slot holds only launchers or whitelisted weapons. Anything else is moved to the inventory, or dropped if there's no room, and the player gets a hint. |

---

## World Management

| Feature | What it does |
|---|---|
| **Garbage System** | Stops the garbage collector from removing vehicles and static weapons, whether alive or destroyed. Each type can be switched on or off. |
| **Safezone** | A zone with a configurable radius, 200 m by default. Inside it:<br>• players can't fire weapons, throw grenades or plant mines<br>• morphine used on another player is applied to the user instead<br>• items players drop are deleted after half a second<br>• radios and binoculars put into crates or vehicle trunks are deleted<br>• equipment break chance is 100%<br><br>The zone is visible only in the World Editor and to Game Masters. Its cleanup scans run only while non-GM players are inside. |
| **Safezone Body Cleanup** | When a player dies or respawns inside a safezone, their body and nearby dropped weapons are removed after a short delay (1 s by default). |

---

## Game Master Tools

| Feature | What it does |
|---|---|
| **QRF Marker** | The GM places a marker and sets its radius, an enemy threshold and a squad. When the number of enemies in the area drops below the threshold, the QRF squad spawns at the marker.<br><br>Spawns are held while players are nearby; the GM sets this outer zone from 5 to 50 m. The marker cancels for good if a player enters its radius. A waves option lets it trigger more than once.<br><br>The GM can pick the squad from a dropdown, which shows only squads of the faction in the zone, or right-click a placed group and choose **Set as QRF Squad**. A personal **Show QRF Area** toggle lets each GM see the zone. |
| **QRF Backup** | The GM places a spawner and right-clicks a squad, then chooses **Assign QRF to Squad**. When that squad falls below a set strength, reinforcements spawn and are given a waypoint to the squad's last known position. It has the same waves and player checks as the QRF Marker. |
| **GM Budget Toggle** | Adds an **Enforce Game Master Budgets** option to the GM Game Settings. When it is off, GMs can place props, AI, vehicles, waypoints and systems without hitting budget caps. Conflict base-building budgets are not affected. The mission maker sets the default in the game mode. |

---

## Configuration

`CSMY_Settings.json` has one section per feature: Beacon Teleport, Wave Respawn, Death Screen, Unconscious Comms, Keep Weapon When Unconscious, Third-Person Restriction, Equipment Break, Weapon Slot Restriction, Garbage System, Safezone and QRF.

---

## Requirements

- ArmA Reforger (dedicated server recommended)

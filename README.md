<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance%20II-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

**English** · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Kingdom Come Co-Deliverance 2** — co-op for **Kingdom Come: Deliverance II**: explore Bohemia together, up to 4 players. **The main story is not shared yet:** everyone plays it in their own game.

> **Beta (v0.1.28) — expect bugs.** Explore Bohemia together: up to 4 players see each other walk, run, crouch, ride,
> fight (attacks and blocks are mirrored) and wear their own clothes. NPCs and animals around you are shared, loot from
> chests and bodies can be shared, XP is split with friends nearby, sleep/wait and fast travel work as a group, pings
> and a compass show where your friends are. The host's side quests can go on in your game too (new, off until you turn
> it on in F7); the main story and saves are not shared yet. Reports from the beta help a lot: press F7 or write on the
> Nexus page.

## What works now
- Up to 4 players. Join through a Steam invite or a short lobby code, also in the middle of a game.
- One world around you: NPCs, animals, enemies and loot are shared with the friends next to you.
- The host's side quests can go on in your game too (off until you turn it on in F7).
- Dialogue choices by vote with the friends standing near.
- If the host leaves, another player takes over.
- Realistic HUD: no health bars over friends, names only up close.
- Your own saves are safe: you can't save while you are in a friend's game. To keep what you did there, leave the session first, then save. This doesn't work with the host's side quests turned on: then saving stays locked until you load a save.

## Not there yet, planned
- A shared main story. Until then every player does the main quests in their own game; you see short news of what the host does.
- Cutscenes together, with a "wait for everyone" timer.
- Your own character or a story companion instead of a copy of Henry.
- A list of public games to pick from.
- A separate co-op save slot.
- A check of items and money that appear from nowhere.

## Install
1. Download the latest release and unzip it anywhere.
2. Run `install.bat` (it finds the game through Steam).
3. Start the game from Steam as usual.

Uninstall: `uninstall.bat`. Your saves are not touched.

## How to play (for now)
Open the console with `~`:
- `coop_host` creates a friends-only session (`coop_host public` for the public list), `coop_invite` opens the Steam invite dialog.
- `coop_join CODE` joins with the code the host sees.
- `coop_status` · `coop_leave`.

Co-op menu: press **F7** (host, invite, join with a code, leave, voice). The menu and the notices follow the game's language.
Ping: **middle mouse button** marks what you look at for everyone. Partners far away show under the compass.
Sleep / wait (**T** or a bed): time only skips when everyone confirms; the last one to confirm starts it for all.
Fast travel: partners who were next to you can press **F8** within 30 s to follow.
Dice: stand next to a partner, **F7** → "Play dice with ..." (the game's rules, optional stake).
Race: stand next to a partner, **F7** → "Race with ..." (on foot or on horseback, to a nearby village or a place you remembered, optional stake; the finish shows under the compass).
Talk to a friend: walk up to a partner and press **E** at the game's own "Talk" prompt: give money or an item, play dice or race right from the conversation. Trade: "Trade with ..." (from the conversation or **F7**): both put things and money on offer, both agree, then they change hands.
Team perks: a "Fellowship" branch that grows only by playing together (fights with a friend near, dice and races, helping a friend up, time together): 8 levels, a perk for each, picked in **F7** → "Fellowship". Fast travel together: a host rule in **F7** ("Fast travel: together", voted on when others are in) takes everyone within 30 m along at once.
Archery: at a shooting range (Zikmund's camp, Bylany near Kuttenberg, ...) stand next to a partner, **F7** → "Archery with ..." (on foot or on horseback, 5 or 10 arrows, optional stake; the game's contest scoring: 5 for the centre, 2 for the inner ring, 1 for the board).
Talking: the others see who you talk to and can talk to the same person at the same time, since everyone has their own story. (With the host's side quests on in your game, the NPC the host talks to is free again when the host is done.)
Dialogue choices: partners within 30 m vote on the answer (**F7**, the one who talks can also press **1-9**); the most votes win. Each answer shows who picked it.
Knocked-out NPCs: an NPC knocked out in a friend's game lies unconscious in yours too and gets up with theirs; one you knock out near a friend is knocked out in their game as well.
Host's side quests: turn on **F7** → "Host's side quests in my game" and the side quests of the host start, advance and end in your game too, with the game's own banners and journal. What you have finished stays finished. Your saves stay your own: after that, saving is locked until you load a save. Without it, and for the main story, you see short news of what the host does. When a quest pays, the host finds "Reward share" in **F7** and can give every friend standing next to them an equal part.
Fights: a friend's hits on an enemy count in everyone's game, an enemy killed by one player falls dead in the same spot on every screen, and a body holds the same loot for everyone. Knocked down: you are down for 60 s, hits no longer hurt you, and a friend next to you helps you up (then 5 s of protection). Enemies now also go for your friends: in a fight they spread over all players who are up, and a fight in one player's game starts in the others' too. Enemies mostly fight the same player on every screen, so they also stand in about the same place for everyone; an enemy from a camp can still calm down on one screen while it fights on another. Not shared yet: the single blows, each player's game still plays its own.

Chat: press **Y**, type, **Enter** sends, **Esc** cancels.

## Crash reports
When the mod crashes or hits an error, it sends a report (stack trace, game and mod version, no personal data)
so it can be fixed. To turn this off, put this in `Bin\Win64MasterMasterSteamPGO\co_deliverance.ini`:
```
[telemetry]
send_reports=0
```

## Requirements
Kingdom Come: Deliverance II on Steam (game version 1.5.6). Everyone needs the same mod version.
Older game builds (e.g. 1.5.0) are not supported: update the game. If `coop_host` answers that the mod is not active, `dinput8.dll` is missing or the game version doesn't fit: see `Bin\Win64MasterMasterSteamPGO\co_deliverance.log`.

## License
© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on GitHub and on [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073). You may play it, show it in videos and streams (name the mod, its author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections. Re-uploads, modified versions, translations and reusing the code need my permission — Discord: **immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

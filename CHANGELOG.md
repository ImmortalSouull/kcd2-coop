# Changelog

## 0.1.28 (28 Dec 2026)
Talking to people and sleeping together, from your comments.
- **You can talk to the same person at the same time.** Until now somebody a player talked to was closed to everyone else, so next to
  the host a guest often couldn't start a conversation at all. Everyone has their own story, so there is no reason to wait any
  more. Only with the host's side quests turned on in your game you still wait until the host is done with that person.
- Votes on an answer don't wait for a friend who is in a conversation of their own.
- **Sleeping together in a bed:** whoever chose to sleep first now lies down in that bed again by themselves when the last player
  agrees. Until now the time passed for them as plain waiting, not as sleep.
- Fixed: right after a rest together, the next one could begin without asking the others.
- Error reports say whether the mod's scripts are the original ones: some came from an edited copy and named lines we don't have.
  Still nothing personal in them.

## 0.1.27 (21 Dec 2026)
Enemies from a camp fight on your screen too.
- **An enemy that fights you in a friend's game now attacks you in yours.** Until now a calm camp enemy stood by the fire on your
  screen until you struck first (tests: with 2 and 4 players: attacked in 0 of 6 tries before, in 5 of 6 now; in the sixth all four were on their way).
  An enemy that goes for a friend can still calm down on your screen.

## 0.1.26 (21 Dec 2026)
The co-op menu looks like the game's own, the mod speaks your language.
- **F7 is a page of the game's own menu now:** its letters, its look, the mouse works, a scrollbar and hints at the bottom. In the
  pause menu it is still the old small text (the game needs its menu there itself).
- **Seven languages:** the menu and the notices follow the game's language: English, Russian, Polish, German, Spanish, Brazilian
  Portuguese, Simplified Chinese; the menu also in Czech. New notices: Spanish, Portuguese, Chinese.
- **A friend in a cutscene:** the others are told, the menu says so, the "away" rule does not count that time, hits of friends do no
  harm, a running race, archery match or dice game is called off and the stakes go back. Not seen with a real cutscene yet.
- Fixed: two votes or duels started at the same moment on two PCs could get the same number.

## 0.1.25 (21 Dec 2026)
Fights on the same enemies, trading, quest rewards.
- **Enemies go for the same player on every screen much more often** (tests: 75 % of the looks instead of 0-35 %). One game
  decides, the others follow, so they also stand in about the same place for everyone. The single blows are still each game's own.
  Known: an enemy from a camp can calm down on a friend's screen while it still fights on yours.
- **Trading with a friend** (F7 or the conversation -> "Trade with ..."): both put things and money on offer, both agree, then
  they change hands. A changed offer needs a new "Agree"; nothing is lost when an offer changes, somebody walks away or leaves.
- **Reward share:** when one of the host's quests pays, F7 shows "Reward share for ...": an equal part for every friend next to
  the host.
- Keys and quest things can't be given away or traded: without them a quest can't go on.
- A gift arrives only when you accepted it, and only once.
- **Fixed: shared experience out of nothing.** When a temporary effect of one player began or ended (tiredness, a wound, a
  potion), also in the middle of a fight, the others got hundreds of points for it. Now only real experience is shared.

## 0.1.24 (21 Dec 2026)
Privacy of the automatic reports. Nothing changes in the game itself.
- Nothing personal in error reports any more, checked in the whole code with made-up players: names (Windows, PC, Steam, nicknames), IP addresses, Steam and other ids, mail addresses and folder paths are taken out of every text before it is sent.
- No memory dumps are sent, and the report server no longer works out a city from the sender's address.
- Reports still waiting on your PC from older versions are deleted, not sent.
- The mod's own log (co_deliverance.log) goes through the same filter, so it is safe to post.

## 0.1.23 (21 Dec 2026)
Shared quests, first version. Tested with 1, 2 and 3 fake friends (tools/quest_test.ps1) and two real game copies.
- **The host's side quests go on in a friend's game** (F7 -> "Host's side quests in my game", off by default): start, every
  objective, end, set in the game's own quest graph, so banner, journal and quest scripts are the game's. A friend who joins
  gets the running ones. Forward only. Main story quests and "malir" (begins with a scene) are never set.
- **News:** what the host starts and finishes, in all notice languages, for everything that is not set in your own game.
- **Save lock** stays after a session that put host quests into the game, until a save is loaded.
- **A loaded save is noticed now** (saves.lua): the old check compared the player's id, which is always the same in KCD2.
  An unsaved marker entity that a load removes is the sign. The lock and the shared meal perk (team.lua) use it.
- Fellowship XP for a side quest done (T.questDone was there without a caller).
- 100 side quests started one after another without a crash (tools/quest_scenes.ps1).

## 0.1.22 (21 Dec 2026)
Crash fix for 0.1.21: update if you play with torches.
- **Fixed: the game could freeze, fill all memory and crash when friends had torches in their hands** (0.1.21 only).
  The torch light was a character attachment (SetAttachmentLight); the engine updates attachments in parallel jobs and
  its octree list of lights could become a ring, the next query of all lights never ended (dump: COctreeNode, node type
  3, a 3.4 GB array). The light is now a light slot of the figure (LoadLight, slot 20) moved to the hand every frame
  from Lua. Stress test, 3 friends, torches taken away and given back 20 times a second: 0.1.21 code hung after 16 s
  with the same call stack, 0.1.22 ran 240 s (4364 rounds) with flat memory.
- **A friend on horseback holds the torch up** (it hung from the reins hand into the horse's neck): the game's own horse
  arm clips; walking and running use their own arm clips too.
- **A friend without a torch no longer gets the torch of the friend who used that figure before.**
- tools/deploy.py stops when version.h, core.lua, mod.manifest and the built dll do not agree.

## 0.1.21 (21 Dec 2026)
Torchlight. Tested at night at a graveyard with 1, 2 and 3 fake friends (tools/torch_test.ps1), one game copy.
- **A friend's torch gives light on your screen** (0.1.20 known issue): the game's own torch light
  (player.human:GetTorchLightArchetype -> Light.GetLightDesc, no shadows) on a bone attachment above the flame, so it
  moves with the hand. The full light description is needed: the short one tried in 0.1.20 washed the screen white.
- **The torch sits in the fist:** the shaft goes 18 cm down through the hand (it hovered above it); flame and light moved
  down with it.
- torchOff removes the light too, and the 1 s check puts it back when the game rebuilds the figure (checked for 1-3).

## 0.1.20 (20 Dec 2026)
Far calm enemies join a friend's fight, torches in friends' hands. Tested at the treasure hunters' camp near Kuttenberg
with fake friends (1, 2 and 3) and two real game copies for the torch.
- **Calm enemies far from a figure are brought over** (0.1.19 known issue): a calm NPC sent at a figure 25+ m away
  never paths there (stimulus, combat sound, AI messages, StartFollow, skirmish join, a real hated NPC: no movement).
  An enemy sent at a figure from farther than 6 m is now put 2.5 m from it, on its own side, facing it, only while
  neither spot is in our view, then told again (aggro.lua A.BRING). Camp: 25 m 2 of 3, 50 m 2 of 2 fought (0.1.19:
  0 of 3); 3 and 4 players: 10 brought, 8 fought the right figure within 8 s (1 faced it without fighting in the test
  window, 1 put back by the game).
- **Put back by the game -> brought again:** 3 s after a move, an enemy that is calm, alive and far from the figure
  again is brought again, also from beyond 150 m, 3 moves at most (A.BRING_CHECK / A.BRING_TRIES; offline tests).
- **Friend's torch shown on the figure** (world flag 1024): torch model at the left hand, flame particles, the
  torch-holding arm clip (not on a horse); no light (the game's attachment light washed the screen white).
- **"EF" sends calm copies at the reporting partner's figure first** (A.REPORTER, from KCD1 0.4.5).
- Known: nothing is moved while the figure or the enemy is in our view.

## 0.1.19 (17 Dec 2026)
Weapons in your friends' hands and calm enemies that fight. Tested with two real game copies (treasure hunters' camp
near Kuttenberg, the Kuttenberg market) and with 3 and 4 players (fake friends).
- **Bows and crossbows are visible in a friend's hands** (player report: no crossbow in the Prologue wall fight). The
  sender's weapon kind now knows the 57 missile weapons (8 bow, 9 crossbow, 10 gun); the figure draws its ranged set
  (the game's "draw weapon" only draws melee) and plays the loaded bow / crossbow idle and walk. 2 copies: crossbow,
  bow, sword, sword and shield, polearm, holster all right; 3 and 4 players: crossbow / bow / sword / holster cycle
  right on every figure.
- **Story weapons and armour shown with a stand-in:** the game refuses quest items on an NPC, so the figure now gets a
  non-quest item with the same model (47 items, e.g. Radzig's sword -> Henry's longsword).
- **Gear changes swap only what changed** (no more naked figure for a moment on a weapon switch).
- **A friend's figure can no longer die on your screen:** it gets the game's immortality effect, and a figure found
  dead is drawn again on a new entity (before: dead for the session, enemies ignored that friend). 0 deaths in 125
  enemy hits in the tests.
- **Calm enemies sent at a friend fight him:** after a friend's hit the figure kept the hated faction only 6 s while
  the enemy was still walking over, so it arrived at a figure it no longer hated and stood. The fight now stays on
  while a sent enemy walks over (up to 45 s). Camp test with the figure 3 m away: fights 3 of 3 (first hit 10-16 s),
  0.1.18 logic 1 of 3. 3 players: all 4 bandits fought, 2 on each figure; 4 players: 4 bandits on 2 of 3 figures.
- Checked, no change needed: a friend calling his horse shows one horse with him on it, no ghost horse; NPC jumps in
  sight in the Kuttenberg market 0 / min (host) and 2 / min (friend).
- Known: a calm enemy 25 m or more from the figure is still not drawn in (0 of 3, also with the native skirmish join);
  a torch in a friend's hand is not visible.

## 0.1.18 (15 Dec 2026)
Loot fixes and a fairer split of enemies. Tested with two real game copies at the treasure hunters' camp near
Kuttenberg and with 4 players (2 fake friends).
- **One item of every body and chest was skipped.** The game counts inventory slots from 0 and the mod read them from
  1: the first item of a body was never synced or removed, item counts were one short, and a friend's figure could
  miss one piece of worn gear. All inventory reads fixed (body lists now identical on both screens, first item
  included; also with 4 players).
- **Keys and quest items stay with their owner.** 486 items from the game's own tables (quest items, keys, quest
  props) are never shared: taking one doesn't take it from your friends' bodies and chests, and the host's body list
  never adds or removes one in another game. Everybody keeps his own story items.
- **Fairer split of enemies.** When a fight starts in a friend's game, the same enemies in your game are now sent at
  the nearest player who still has room (about enemies / players each), not all at the nearest one. A friend's
  figure with more than its share of enemies while another player in the fight has room is left alone for a moment,
  so its extra enemies pick someone else. A hit by a friend on a calm enemy also puts the friend's figure in the
  fight in your game.
- Known: a calm enemy in your game sent at a friend far away may only walk over without fighting; the "left alone
  for a moment" rule was not seen acting in our tests (it only acts when one figure draws more than its share).

## 0.1.17 (15 Dec 2026)
Co-op fights, part three: enemies go for your friends. Tested with two real game copies at the treasure hunters' camp
near Kuttenberg (4 bandits from the save) and with 4 players (2 fake friends).
- **Enemies fight your friends' figures.** The friends' figures are now real NPCs the game's AI can address (native
  spawn with a WUID). While a fight is on, each figure of a player who is up takes a faction the enemies hate (the
  travellers of random events, hated by the bandits of both regions, liked by everyone else) and joins the fight of
  every fighting enemy near it, so the game's own targeting spreads the enemies over all players. Host's screen: 2 of
  4 bandits on the friend's figure after the fight started on the host, later 4 of 4 when the friend stood in the
  middle of the camp; 73 enemy hits on the friend's figure in 90 s (0.1.16: 0).
- **A fight in one game starts in the others':** fighting enemies are announced, and a calm copy of them in another
  game is sent at the nearest player who is up (the friend's copy joined in, 31 hits on the host's figure there).
- **Downed player's figure:** back to its own faction, the enemies turn away from it on the other screens.
- After the fight (6 s without fighting enemies) the figures get their own faction back. Saves made during a co-op
  fight load solo with no figure and no errors.

## 0.1.16 (15 Dec 2026)
Co-op fights, part two. Same test as 0.1.15: two real game copies at the treasure hunters' camp near Kuttenberg
(4 bandits from the save), 4 players with 2 fake friends.
- **Down = no more hits that count.** While you are down, enemies' hits no longer take health (the game's own
  "no health loss" effect, kept on while down), so they can't knock you out again and again: 22 s and 30 s down among
  4 fighting bandits, no extra knockout (0.1.15: 2-15 per down). The enemies still stand around and swing at you: the
  game's AI can't be told from a script to leave a player alone.
- **5 s of protection after getting up:** health held 4.9 s after a revive in the middle of the fight (before: the
  first hit after getting up counted).
- **One loot for every body:** part of an NPC's gear is rolled by each game on its own, so the same bandit carried
  different items in different games (2 of 4 in our test). Now the host's game sends every body's inventory 2 s after
  the death and the other games make theirs the same: identical lists on both screens after the kill (also with 4
  players). Together with the shared loot from 0.1.0, what one player takes is gone for everybody. Bodies farther
  than 40 m from the host keep their own items.
- Investigated, not possible from a script: making the enemies fight the friend's figure in the host's game (the
  figure has no game ID the AI could target) and making every game run one fight. Next step is native work.
- Friend's swings at an enemy already fighting were parried in our test: that's the enemy's own block in the friend's
  game (every game runs its own fight); the hits that land count everywhere.

## 0.1.15 (15 Dec 2026)
Co-op fights, first part. Measured with two real game copies fighting the treasure hunters' camp near Kuttenberg
(4 bandits from the save), 3 and 4 players with fake friends.
- **Fix: going down in a fight ended the game ("killed while unconscious").** With the mod's downed state (health kept
  at 1) a lethal hit made the game knock the player out, and the enemies then finished him off: the native game over
  ~35 s after going down, with no chance for a friend to help. Now the mod lifts the game's unconsciousness at once
  (the player still lies down) and counts it as "down": 25 s and 55 s down in the middle of the fight, no game over;
  a friend next to you gets you up (auto revive and getUp both checked); alone for 60 s -> the normal "you died".
  Before, a player who stayed down 60 s lay unconscious forever instead of dying.
- **Fix: enemies' battle cries counted as a conversation:** "X talks to: <bandit>" notices and the bandits' dialogue
  locked in the middle of a fight (10 in 18 s). Now no conversation during combat, and one has to last 2 s before it
  counts. Next fight: none.
- **Fix: a killed enemy lay in a different place in each game** (4.7 m apart; 9 m in a staged test). When the owner's
  game reports the death, the body is put where it fell there: 0.4 m; 0.2-1.4 m for all 4 bodies of a fight.
- **Friend's jumps:** the figure now lands with the game's own falling / landing animation (before it kept walking in
  the air). The take-off is not shown yet.
- **Fix: getting off a horse:** the figure's dismount animation is no longer cut (the mod took the body over in the
  middle of it: 3-12 dropped animation starts per dismount, 0 now).
- Checked: a friend's hits on an enemy count in the host's game (-20 -> 80 on both; with 3 and 4 players 90 -> 80 ->
  70), the enemy's health follows the host's, deaths sync.
- Not yet (0.1.16): every game still runs its own fight (the same bandit can stand in different places and fight a
  different player in each game), enemies never pick the friend's figure, each game has its own loot on a body.

## 0.1.14 (15 Dec 2026)
- **Fix: a friend's figure slowly turning round while standing** (player report on 0.1.12, open in 0.1.13). The game's
  animation system (Mannequin) kept the figure in its "turn on the spot" state and restarted the idle-turn blendspace
  on its body layer every ~2 s; the blendspace's root motion turned the body ~0.9 degrees a frame, and while it ran
  the character never took the yaw the mod set. Now the figure's body animations belong to the mod while it is on foot
  (CoopNative.animOwn: the engine's layer-0 starts and layer 0-2 stops on that skeleton are dropped), so it faces the
  friend's direction. Measured in Kutna Hora, 90 s, both game copies: the friend's figure turned 21-35 deg/s (net up
  to 1800 deg) with 0.1.13, 2.1-2.2 deg/s idle sway with net 0-5 deg now, at 2, 3 and 4 players; a 60 s yaw log on every
  screen: 0 frames more than 5 degrees off the friend's yaw. Turning (+90 / -135 degrees), walking and running sync as
  before. Not owned while riding or getting off a horse (those animations stay the game's).
- **The idle is the game's real one** (`relaxed_idle_both`, the clip the game's own idle plays): "relaxed_idle" is no
  clip (length 0) - what was seen was the turn blendspace. The Mannequin's restarts also stopped the combat legs layer
  every 2 s; no more.
- **Rejoin without rebuilding the figure:** the look (always the local player's) is copied once per pooled figure, not
  on every rejoin, and a freshly copied figure is left alone (position only) for 1.5 s. The two game crashes in the
  0.1.13 tests (Mannequin action controller, worker thread) came about a second after such a rebuild. 80 rejoins with
  0.1.13 (80 look copies) and 80 with 0.1.14 (3 look copies per game): no crash either way.
- NPC sync unchanged; re-measured with 2 players (per minute, 0.1.13 -> 0.1.14): host jumps 72.9 -> 2.0, client jumps
  158 -> 42.6 (second run 26.5), client corrections 75 -> 31, in sight 1.3 -> 0 (host) / 1.3 -> 2.0 (client, 3 events
  vs 2; second run 0).

## 0.1.13 (15 Dec 2026)
- **Fix: NPCs teleporting, resetting and changing animations with friends nearby** (player report on 0.1.12). Every NPC
  belonged to the game of the nearest player, but each game judged "nearest" with its own copy of the NPC, and the
  copies are never in the same place (each game runs the NPC's own plans). So two games often both ran the same NPC,
  and each put it back where the other had it, several times a second. Now the host's game leads: an NPC near the host
  is run by the host's game; a friend's game only runs NPCs that no higher-ranked player is near. The other games put
  an NPC back only when it is more than 3 m off AND out of sight (behind you, off-screen or over 35 m away), at most
  once per update, and less often (4 s up to 60 s) when it keeps walking off. Measured in Kutna Hora with 2, 3 and 4
  players: the host's game moves no NPC any more (was 1100-1600 times a minute), a friend's game ~75 times a minute,
  out of sight only (was 2100-2500 times a minute, in sight too). An NPC the game itself puts back (it glides it back
  ~2 s after a correction) is left to the game.
- **Fix: a friend's figure shaking / turning when the friend looked sideways** (free look on a horse, right after a
  teleport): it turned toward where the friend's camera looked and was turned back every frame. It now only tilts the
  head up / down.
- **Fix: your own horse could be moved onto your friend's horse.** Both games load the same horse from the save, so it
  was synced like an NPC and ended up inside the friend's horse; the friend's figure then could not get off and turned
  with the horse. Your own horse is never synced now; a friend's figure stuck on its horse is taken off it.
- **Not fixed yet:** a friend's figure can still slowly turn round while standing (20-30 degrees a second in the
  test). The game turns the puppet's internal facing between our frames (our SetWorldAngles is undone before it is
  drawn), also with 0.1.12 and with the look turned off. Next update.

## 0.1.12 (14 Dec 2026)
- **Knocked-out NPCs in co-op** (ported from the KCD1 mod, friends' list "stunning NPCs together"): every NPC belongs to
  the game of the nearest player. While the owner's NPC is unconscious, the friends' copies lie unconscious too (the
  game's own non-saved unconsciousness) and get up with it, or when the session ends. Knocking out an NPC a friend's
  game owns knocks it out in the friend's game too (the game's own knockout). NPCs that can't be knocked out (some
  quest people) are left alone after three tries. Checked in the game with 1, 2 and 3 fake friends
  (tools/npc_ko_test.ps1); tests/test_npc.py +15 cases (now part of the package build).
- **Fix: stutter while in a session.** Every 2 s the mod checks which items you wear (so friends see your clothes); the
  memory check behind it took ~16 ms per item on the test PC, so with 232 items in the inventory the game stood still
  for ~3.7 s every 2 s while friends were connected (the game ran at under 1 frame a second). Now the whole check takes
  under a millisecond; the same items are found.

## 0.1.11 (11 Dec 2026)
- **A clear answer when the mod can't start:** with an older game build (crash reports showed players on game 1.5.0;
  the mod is made for 1.5.6, the current Steam version) or without `dinput8.dll` in `Bin\Win64MasterMasterSteamPGO`
  (some mod managers copy only the Mods folder), the co-op stayed off silently and `coop_host` did nothing useful. Now
  the console says why when the game starts and on every co-op command (`coop_host`, `coop_join`, ...): update the game
  / install with `install.bat`, details in `co_deliverance.log`.
- Error reports for an unsupported game build now name the engine functions that were not found, the game's Bin folder
  and the build stamp of WHGame.dll (so a new game patch can be told apart from an old or non-Steam copy).
- Horse archery against a friend (0.1.10) checked in the game on horseback with 1 to 3 fake friends: invitation while
  mounted, countdown, stake, arrows shot from the saddle counted, the stake given back when the match is called off.

## 0.1.10 (9 Dec 2026)
- **Archery against a friend** (ported from the KCD1 mod, archery.lua): at one of the game's shooting ranges (Zikmund's
  camp, the Bylany range near Kuttenberg, ...; the huntsman range near Trosky has targets only during its quest) F7 / talk to a friend ->
  "Archery with ...": on foot or on horseback, 5 or 10 arrows each, no stake / 10 / 50 / 100 groschen. Countdown, then
  every player's own arrows are scored by the game's own archery contest rules: 5 points in the centre (under 15 cm), 2 in
  the inner ring (30 cm), 1 for the rest of the board; a straw dummy or a bird of the horse archery tracks gives 5. More
  points win both stakes, a draw gives them back; a played match counts for the Fellowship. Bows and arrows are known by
  their item class (the game's item tables), not by name. Notices in RU / PL / DE / CZ too. tests/test_archery.py (2 to 4
  players), tools/archery_test.ps1 in the game with 1 to 3 fake friends (real arrows fired from the test).
- A hit's distance from the centre is measured in the board's plane (the hit point lies on the board's front face).

## 0.1.9 (9 Dec 2026)
- **Team perks, the "Fellowship" branch** (ported from the KCD1 mod, team.lua): a perk branch of its own that grows only
  by playing together: fighting with a friend near, dice and races with friends, helping a friend up, time spent together.
  8 levels, a perk point for each; perks are picked in the co-op menu (F7 > "Fellowship"): Shoulder to Shoulder, Quick
  Hands, Field Medic, Second Wind, Shared Pot, Rallying Cry, Leave No One Behind, Brothers in Arms. Notices in RU / PL /
  DE / CZ too. tests/test_team.py (2 to 4 players); tools/team_test.ps1 in the game with 1 to 3 fake friends.
- **Fast travel together:** a new lobby rule (F7 menu, host; with other players it goes to a vote): "Fast travel:
  together". When someone travels from the map, the players who stood within 30 m of them come along at once, no F8.
  Riding or knocked down, the usual "F8 to follow" offer stays. Default "alone", as before. The travel notice now
  comes 4 s after arriving. Not checked in the game with two players yet.

## 0.1.8 (6 Dec 2026)
- **`coop_host` works on its own again:** typed without a word after it, the console answered "not enough arguments"
  (Nexus report): the command passed `%1`, which the engine requires. `coop_host`, `coop_voice` and `coop_voicetest`
  now take `%line`, so `coop_host` = private lobby (friends), `coop_host public` = anyone with the code.

## 0.1.7 (4 Dec 2026)
- **Talk to a friend** (ported from the KCD1 mod, friendtalk.lua): the game's own "Talk" prompt appears on a partner's
  figure (our GetActions on the puppet, as BasicAIActions does for NPCs; KCD2's Action() has no npcName()), E opens the
  co-op menu on that friend's page: give money / an item, dice, race, their invitations, "End the conversation".
- menu.lua: the item list for "Give an item" is a page of its own (the session entries no longer show above it);
  M.partnerEntries() is shared by the main page and the conversation.
- tools/friendtalk_test.ps1 (1 to 3 fake partners) passes; a real E press opens the conversation; dice, race, talk and
  dialogvote tests pass again with 1 and 3 partners.

## 0.1.6 (4 Dec 2026)
- **The mod loads next to other mod managers:** when `Mods\mod_order.txt` exists (Vortex and other managers write it)
  the game enables ONLY the mods listed there ("[Mod] 0 mods enabled"), so the co-op Lua never loaded and `coop_host`
  was an "unknown command" (Nexus report). dinput8.dll runs before the engine reads that file and adds
  `co_deliverance` to it; install.ps1 does the same. Tested in the game: list without us -> "1 mods enabled" on the
  first start. Console commands are not case-sensitive (`Coop_Status` works).

## 0.1.5 (4 Dec 2026)
- **Race with a friend** (ported from the KCD1 mod): F7 -> "Race with ..." next to a partner: on foot or on horseback, to
  one of the nearest villages or a remembered place, no stake / 10 / 50 / 100 groschen. Countdown, false start, the finish
  under the compass (markers.extra), the inviter is the referee and compares each player's own time. tests/test_race.py,
  tools/race_test.ps1 (1 to 3 fake partners: win, lose, false start) pass.
- **Money in real groschen:** the groschen item counts tenths (59825 pieces = 5982.5 groschen in inventory:GetMoney()),
  so dice stakes and "Give N groschen" moved a tenth of the amount. trade.lua: T.UNIT = 10, T.raw(), T.money() whole
  groschen.
- **No puppets after a session:** "T" messages still queued when we left re-created the old players' puppets, which held
  every slot; the next session's players got none and "no free puppet slot" was logged every frame (a test game crashed
  after a million lines). net.lua drops data while idle, world.lua spawns puppets only in a session and logs the slot
  warning once per 10 s.
- tools/fake_peer.py: --race; --mirror echoes only the host's position (several fakes echoed each other in a loop).

## 0.1.4 (3 Dec 2026)
- **Votes shown at the dialogue choices:** during a dialogue vote the talker's own list of answers shows who chose
  what, right next to each answer ("Хочу сходить в баньку.  [Anna, Bara]"), and it updates with every vote. Partners
  see the same names in their F7 list. (Native: the choice labels are swapped for the mod's own text only while the
  game copies the list into the HUD; the selection is put back after each update.)

## 0.1.3 (3 Dec 2026)
- **Dialogue choices by vote:** when a player talks to someone with partners within 30 m, everyone near chooses the
  answer: the co-op menu (F7) shows the choices in each player's game language, the one who talks can also press 1-9.
  When everyone voted (or the lobby's vote time is up) the most votes win (a tie: random among the tied; no votes: the
  answer that is selected), and the talker's game takes it. Ported from the KCD1 mod; KCD2 has no dialogue events for
  mods, so the mod reads the game's choice list itself. Tested in the game with 1 to 3 fake partners
  (tools/dialogvote_test.ps1).
- Our own injected keys now pass the mod's keyboard block (needed by the vote; real keys stay blocked).

## 0.1.2 (3 Dec 2026)
- The mod does nothing when another program (an injector, a launcher) loads its dinput8.dll outside the game; crash
  reports no longer show the Windows account name in file paths.
- Notices in the game's language: Russian, Polish, German and Czech (other languages keep English; the log stays English).
- **Who talks to whom:** when a player starts a dialogue, the others see "<name> talks to:" with the NPC's name in their
  own game language, and that NPC can't be talked to in their games until the dialogue ends (so two players never run
  the same quest dialogue at once). Released when the player leaves or the session ends. Ported from the KCD1 mod;
  tested in the game with 1 to 3 fake partners (tools/talk_test.ps1).
- **Dice between players** (F7, a partner next to you: "Play dice with ..."): the game's rules (Farkle: 1 = 100, 5 = 50,
  three of a kind, straights), 1500 / 3000 / 4000 points to win, no stake or 10 / 50 / 100 groschen. Stakes are taken when
  the game starts and the winner gets both; a game that breaks off (someone leaves) gives everyone their own back.
  Ported from the KCD1 mod; tests/test_dice.py and tools/dice_test.ps1 (1 to 3 partners) pass.

## 0.1.1 (3 Dec 2026)
- **Joining over Steam:** the host now accepts the players in its lobby. Before, it waited for a new player's first
  message, which could only arrive after it had accepted them, so joining could not work. Not yet tested with two accounts.
- **NPCs with different saves:** an NPC that was already dead in one player's save could be killed in another player's
  game, where a host could save it. Names are now compared too, and only deaths that happen during the session count.
- Clock: the host follows a client whose time jumped ahead again (the trade messages had replaced that handler).
- A downed player gets up when nobody is left who could help, instead of staying down and dying.
- Tested in the game with 1 to 3 fake partners: NPC names in the NPC sync, wrong-name damage ignored, a death from
  another save not passed on, the clock catch-up, getting up alone.

## 0.1.0 beta (30 Nov 2026)
### World
- Group fast travel: partners who stood within 30 m of a player who fast-travelled can press F8 within 30 s to
  follow them (everyone chooses for themselves).
- Clock: a client whose time jumps ahead (fast travel takes hours) now moves everybody's time forward instead of
  running slowly for a long while.
- Sleep / wait together: time only skips when everybody rests. Confirming sleep or wait (T or a bed) while someone
  isn't ready makes you "ready" (2 minutes, until you walk away or fight) and tells the others; when the last
  player confirms, everybody's game opens the wait dialog by itself and skips the same hours.
- Mods check on join: a player with a mod the host doesn't run (and that is not on the cosmetic/UI white list)
  is removed with the list of mods to take out.
- Chat messages and co-op notices now appear in the game's own notification list with the game's fonts:
  Russian, Polish, Czech and other letters display correctly (long lines are split).
- Fast travel notice: when a player fast-travels, everyone sees who went where (nearest settlement).
- Ping: the middle mouse button marks the spot, person, chest or horse you look at for everyone (12 s; "enemy!"
  in red for someone in combat with you; off-screen pings show on the compass line).
- Partners further than 8 m show under the compass with their name and distance (an arrow at the edge when they
  are behind you).
- Shared experience: when you gain skill or stat XP, every other player within 30 m gets half of it.
- Shared loot (host rule, default on): what one player takes from a chest or a body, or puts into it, is gone from
  (added to) the same chest or body for everyone. "Personal" loot keeps every player's own copy. F7 menu toggle (a vote
  when others are in the session).
- NPCs and animals near players are shared; each one is run by the nearest player's game: positions, health and deaths are shared; damage you do
  to an NPC counts for everyone (first version).
- Other players appear as characters that follow you smoothly: walk, run and crouch in every direction, jump,
  look up and down where the player looks, wear the clothes the player actually wears.
- Horses: a mounted player rides a horse on everybody else's screen (walk, trot, canter, gallop), mounts and dismounts.
- Name above a player only up close and while you look at them.
- Shared world clock: the host's time of day is used by everybody.

### Combat
- Fists and weapons: the other player's guard stance, attacks and blocks are mirrored.
- In co-op you are not killed outright: lethal damage knocks you down, a friend standing next to you for 5 s helps
  you up; after 60 s alone you die. Friends see when someone dies.
- Friendly fire with full damage (host setting, on by default). Hits on a friend count only when you swung at them.

### Session
- Give money or any carried item to a friend standing next to you (F7); they accept or decline.
- Co-op menu on F7: host, invite friends, join with a lobby code, go to a friend, kick / ban and AFK kick after 10 / 30 min (host),
  leave, voice,
  friendly fire.
- In-game chat: press Y to type (any keyboard layout), Enter to send.
- The host's rules (friendly fire, saves, loot, hardcore...) apply to everybody in the session; changing them
  mid-game takes a vote of all players (F7). Players who are not the host can start a vote to kick someone.
- A connected guest cannot save (the host's world is the shared one; a separate co-op save slot comes later).
- Our helper characters and horses are never written into save games.

## 0.0.1
- First build: the mod loads into the Steam game, Steam lobbies (invite, code, public list), chat, proximity voice,
  host migration, crash reports.

## Nebula Clash QA build qa-2026.12.9

**Download one:**
- `NebulaClash-QA-Setup.exe`: installer (recommended). No admin rights needed; adds shortcuts.
- `NebulaClash-QA-Portable.zip`: unzip and play.

If Windows says "Windows protected your PC", click **More info → Run anyway**.
Updating: close the game, then run the new installer. It replaces your old version in the same place
(never a second copy), clears the old version's compiled graphics, and keeps your saves, score and profile.
Portable zip: unzip it over your old "Nebula Clash" folder and choose Replace.
You don't need Godot installed: the game is a single program with everything built in.

**What's new in this build**
- **Commander orders:** four orders in every single-player battle, on a column of buttons at the left edge (or Q W E R):
  **Focus Fire** (click an enemy ship: the whole fleet goes for it), **Regroup** (strike craft fall back and
  recharge shields 3x as fast), **Scramble** (carriers relaunch lost craft now, or afterburners) and
  **Overcharge** (warships get shields back and hit 25% harder). Each has a cooldown. Enemy commanders
  give orders too, with a warning in the kill feed. Online battles are unchanged.
- **After-action report** after every battle: your most valuable pilot, damage by type (dealt vs taken),
  kills and losses by ship class, and one tip based on what actually killed your ships. In the campaign
  it's the new BATTLE REPORT button on the debrief.
- **Training:** a short guided first battle (main menu → TRAINING). It walks through deployment, what beats
  what, the camera and each order, and the button it wants glows gold. It never touches your saves.
  New players are offered it once.
- **What Beats What:** an animated chart of the counter loop (fighters beat bombers, bombers beat
  warships, warships beat fighters), drawn with your own ships. On the main menu, the pause menu and the
  deployment screen.
- **Bigger moments:** a warship kill gets a slow-motion kill-cam (no longer stacking into a slideshow), and
  frigates get a quick camera jolt. A **flagship** going down gets the full cinematic: letterbox bars,
  "ENEMY FLAGSHIP DOWN" or "FLAGSHIP LOST" and longer slow motion. Battle music now builds as the fight
  heats up, and a comeback shows "THE TIDE TURNS".
- **Pilot traits:** at levels 3, 6 and 9 a campaign pilot earns a trait (pick 1 of 3). Fighters can get
  Ace, Shield Wingman, Survivor or Hotshot; bombers can get Bomber Specialist, Deflector or Evasive. Shown
  as chips on the wing cards. Pilots in older saves get the traits their level has already earned.
- **Memorial Wall:** every pilot and ship lost on any voyage, with their traits, kills and where they fell
  (campaign screen → MEMORIAL, or from the board on the route map).
- **Campaign unlocks, win or lose:** carrier refits (Bastion: armour; Swiftwing: a bigger wing; Arsenal:
  faster guns), doctrines (Strike, Screen, Interceptor) and two new event chains (The Salvagers, The Lost
  Squadron). Pick them in Voyage Orders; locked ones say how to earn them. A **Heat Ladder** line shows
  your best win and the next reward.
- **Weekly Voyage:** one chart for everyone each week, with a set empire and two directives. Your best
  score each week is kept. Launching a new voyage over one in progress now asks first.
- **Settings** now has five tabs. New: **key rebinding** (battle and Conquest map), **controller and
  Steam Deck play** (left stick pointer, A click, B back, D-pad orders in battle, prompts on screen),
  a **colour-blind filter** (three types), ring/diamond **team markers**, **battle HUD size** (80-140%,
  120% on small screens), **reduce flashes**, and switches for the cinematic moments and the music build.
- **Steam groundwork:** achievements, cloud saves and a Next Fest demo are ready on the game side and stay
  off until the Steam version. To try the demo, use the Start-menu shortcut "Nebula Clash (Steam demo
  mode)" or `Play Demo Mode.bat`.

**Also new since qa-2026.12.7** (from qa-2026.12.8)
- **Clean updates:** the installer now always updates the existing install in place (it skips the folder
  choice when the game is already installed), asks you to close the game if it is still running, removes
  leftovers from older builds and clears the old version's compiled shaders, so updates never pile up.
- **En-route events:** about a third of the jumps between planets now bring something on the way: a call
  for help, a fresh wreck, a scout on your tail, a solar flare, a sold-out deal and more (30 events, each at
  most once a voyage). Every choice shows what it gives and costs before you pick (green good, red bad;
  gambles show their odds). Some choices carry into your next fight: fewer or more enemy ships, a damage
  boost or penalty for your wing, no surprises, or a guaranteed ambush. A few come back later depending on
  what you chose.
- **Fleets in motion on the route map:** a jump now spools up with a flash, burns down the lane with
  engine flames, streaks and a wake behind every ship, and flares on arrival. Coalition patrols visibly fly
  their lanes toward you instead of teleporting, and the ones close by sweep their sensors your way.
- **A richer route map:** drifting gas clouds tinted by act, glowing planet atmospheres, twinkling stars
  and shooting stars, a pulse along the route you've flown, tumbling rocks at asteroid fields and
  crackling ion storms.
- **More information before you jump:** a five-diamond threat rating on every stop with a fight, judged
  against your fleet as it is now. Hover a stop for its threat, the enemy, what it gives, the supply cost
  and the chance of an en-route event. The jump panel adds a threat line, the en-route chance and where
  the lanes lead next.

**Also new since qa-2026.12.5** (from qa-2026.12.7 and qa-2026.12.6)
- **Long-session memory fix:** every finished battle stayed in memory for the rest of the session, and so
  did the menu backdrop battles and the cutscenes. Over hours of campaign that kept piling up, which is the
  likely cause of crashes after long sessions. Finished battles are now fully cleared, so memory use stays
  flat no matter how long you play.
- **Automatic crash reports:** if the game ever closes on its own, the next launch saves a crash report to
  `Documents\Nebula Clash QA Reports\<date>_crash` (the game's log plus the last screen and memory use it
  recorded). Please send that folder with a line about what you were doing.
- **Fleet deployment:** before every Tournament and Campaign fight, you place your fleet on your half of
  the map. Drag ships, box-select groups, or pick a formation (Line, Wedge, Flanks, Escort). The enemy
  starts in a random formation on its own half and is shown while you plan. Press BEGIN BATTLE or Enter.
- **Campaign events:** some campaign fights now take a turn: an ambush from behind, a pincer from both
  flanks, enemy reinforcements, an old minefield, or a supply drop. Each empire also has friendly colours
  whose patrols sometimes jump in to help (more often when the enemy brings a partner empire).
- **Campaign map:** you can now pan all the way to the end of the voyage in Acts III and IV. Coalition
  patrols that fall behind now chase you down, and they spread out instead of piling up on one stop.
- **Warships vs strike craft:** frigates and larger take 35% less from strike craft and drone lasers and
  20% less from their missiles. Bomber bombs and missiles still hit warships at full strength, but do 20%
  less to strike craft. Warship point defence, CIWS and flak now hurt strike craft much more,
  especially their shields.
- **Warship range and speed:** warships reach 15% further when shooting at other warships, and all
  warships are 8% faster.
- **Carrier squads:** lost carrier craft relaunch after 50 seconds instead of 60, and now have full
  hull, shields and damage.
- **Sound:** replaced the ringing bell, "ping" and "ting" sounds in combat (shield hits, hull hits,
  big guns, abilities and point defence) with cleaner, punchier ones.
- **Shield hits:** the flash when a shot hits a shield now fades out in a smooth circle. Before, it
  could be cut off by a hard straight edge.
- **Cruiser Defense:** enemy waves were retuned so the defense stays a challenge now that warships
  shrug off more strike craft fire.

**Cruiser Defense** (added in qa-2026.12.4: main menu, or ONLINE PLAY → CRUISER DEFENSE)
- 1 to 6 allied fleets (you, bots, or friends online) hold the line against **50 waves**.
- Pick a flagship: **Battlecruiser**, **Strike Carrier** or **Command Destroyer**.
- After every wave, pick **1 of 5 upgrade cards**. Trade stations come by every few waves.
- Each ally adds 15% more enemies and 2.5% enemy hull, shields and damage. Big teams: try HARD or BRUTAL.

**Known limits**
- Nebula Conquest is single-player only for now; online is coming next.
- Internet play needs the host's router to open UDP port 24680 (most do it automatically). Otherwise,
  forward that port or play on the same network.

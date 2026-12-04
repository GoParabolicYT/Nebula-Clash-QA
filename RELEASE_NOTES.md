## Nebula Clash QA build qa-2026.12.7

**Download one:**
- `NebulaClash-QA-Setup.exe`: installer (recommended). No admin rights needed; adds shortcuts.
- `NebulaClash-QA-Portable.zip`: unzip and play.

If Windows says "Windows protected your PC", click **More info → Run anyway**.
Installing over an older build keeps your saves, score and profile.
You don't need Godot installed: the game is a single program with everything built in.

**What's new in this build**
- **Long-session memory fix:** every finished battle stayed in memory for the rest of the session, and so
  did the menu backdrop battles and the cutscenes. Over hours of campaign that kept piling up, which is the
  likely cause of crashes after long sessions. Finished battles are now fully cleared, so memory use stays
  flat no matter how long you play.
- **Automatic crash reports:** if the game ever closes on its own, the next launch saves a crash report to
  `Documents\Nebula Clash QA Reports\<date>_crash` (the game's log plus the last screen and memory use it
  recorded). Please send that folder with a line about what you were doing.

**Also new since qa-2026.12.5** (from qa-2026.12.6)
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

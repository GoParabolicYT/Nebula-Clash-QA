## Nebula Clash QA build qa-2026.12.13

**Download one:**
- `NebulaClash-QA-Setup.exe`: installer (recommended). No admin rights needed; adds shortcuts.
- `NebulaClash-QA-Portable.zip`: unzip and play.

If Windows says "Windows protected your PC", click **More info → Run anyway**.
Updating: close the game, then run the new installer. It replaces your old version in the same place
(never a second copy), clears the old version's compiled graphics, and keeps your saves, score and profile.
Portable zip: unzip it over your old "Nebula Clash" folder and choose Replace.
You don't need Godot installed: the game is a single program with everything built in.

**What's new in this build**

**Nebula Conquest: playtester fixes**
- **Fixed: captured stations stuck OFFLINE.** Stations on a world you capture go offline, and nothing could
  bring them back. Select one and press **RESTORE ONLINE** (35% of its build cost per level, half price
  while a Relief station on that world is working). Computer empires now repair their captured stations too.
- **Demolish stations:** every built station has a **DEMOLISH** button (press twice to confirm). It frees
  the slot and refunds a quarter of what the station cost. Demolishing a defence platform also gives back
  the garrison room it added.
- **Cancel queued ships:** ships in a shipyard queue that haven't started yet have a **✕**: full refund,
  and everything behind it moves up.
- **Capital ships explained:** in Nebula Conquest the capital ship is the **Cruiser**. Research cards that
  used to say "Capital refit" now say **WARSHIP REFIT · cruisers, carriers, destroyers & frigates**, which
  is what they always upgraded. The supply tooltip lists every class, cruiser included.
- **More warship research:** warship refits now come up about 50% more often in breakthroughs and
  capture rewards.
- **Bigger late game:** logistics upgrades now raise the supply cap to **450** (was 350), with two more
  upgrades at 5,000 and 7,000 credits: more to spend credits on, and bigger fleets once your economy and
  research are rolling.

**Console preview** (Settings → Graphics → Console preview)
- See and play the game the way it is planned for each Xbox: **Series X 60 / 120**, **Series S 60 / 120**
  and **Xbox One**. Each applies that console's frame-rate limits per mode (Nebula Conquest and All Out
  War at 60, or 30 on Xbox One), its battlefield resolution (native 4K, 1440p, or 720p upscaled to 1080p),
  dynamic resolution in the 120 FPS modes, and its effects budget (sparks and wreckage cut about 35% in the
  120 FPS modes and on Xbox One).
- Only the battlefield is drawn at the lower resolution; the HUD, menus and text stay sharp. A green line
  at the top right of a battle shows the mode, the cap, the battlefield resolution and the frame rate.
  In the 120 FPS modes, **F7** steps through the resolutions so you can compare them.
- Off by default, and battles play out exactly the same in every mode.

**Faster big battles**
- Large Nebula Conquest wars and All Out War use less processing: warships' point-defence guns, close-in
  guns and broadsides, and strike craft picking targets, now only look at nearby ships instead of the whole
  map. Battles play out exactly the same.

**Online play is switched off for now**
- The ONLINE PLAY menu is hidden while Nebula Clash launches on PC and Xbox. It is coming back in a later
  update. Cruiser Defense plays with up to 5 AI allies.

**Also new since qa-2026.12.11** (from qa-2026.12.12): **100 achievements, ready for Xbox**
- **19 new achievements** (100 in all), covering what's been added since the last set:
  - **Commander orders:** give all four in one battle (*Full Command*), kill a warship you marked with
    Focus Fire (*Marked for Death*), have a queued order fire (*Ready on the Line*).
  - **Big moments:** destroy an enemy flagship (*Decapitation*), win after "THE TIDE TURNS" (*The Tide
    Turns*), win 5 in a row (*Unbroken*), win as the Prism Fleet (*Prism Commander*).
  - **Campaign:** a pilot's first trait (*Battle Scars*), one pilot with three traits (*Decorated*),
    launch with a carrier refit (*Refitted*) or a doctrine (*By the Book*), win a Weekly Voyage (*Weekly
    Orders*), answer 20 en-route events (*Long Haul*), finish as 3 different empires (*Many Flags*), see
    all 8 endings (*Every Shore*), visit the Memorial Wall (*Lest We Forget*).
  - **Also:** finish Training (*Graduate*), take a Photo Mode picture (*Say Cheese*), reach wave 40 in
    Cruiser Defense (*Iron Wall*).
- **Xbox ready:** every achievement has its Xbox number and Gamerscore, worth exactly **1000** in all.
  Progress achievements (like "destroy 1,000 craft") show a progress bar, and anything earned offline is
  sent again later. The Xbox side switches on once the Xbox build exists. Steam works the same way.
- **New medal art** for the 19 new achievements, plus the 1920×1080 images and the sheet Xbox needs.
- Your existing achievements and stats carry over untouched.

**Known limits**
- Online play is switched off in this build (coming back later).

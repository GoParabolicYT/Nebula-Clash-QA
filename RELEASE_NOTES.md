## Nebula Clash QA build qa-2026.12.12

**Download one:**
- `NebulaClash-QA-Setup.exe`: installer (recommended). No admin rights needed; adds shortcuts.
- `NebulaClash-QA-Portable.zip`: unzip and play.

If Windows says "Windows protected your PC", click **More info → Run anyway**.
Updating: close the game, then run the new installer. It replaces your old version in the same place
(never a second copy), clears the old version's compiled graphics, and keeps your saves, score and profile.
Portable zip: unzip it over your old "Nebula Clash" folder and choose Replace.
You don't need Godot installed: the game is a single program with everything built in.

**What's new in this build: 100 achievements, ready for Xbox**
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

**Also new since qa-2026.12.10** (from qa-2026.12.11): **full Xbox controller support**
Built for Xbox Series X|S and Xbox One controllers (Steam Deck works too). The whole game plays on a
controller, and moving the mouse switches straight back.
- **Menus:** the D-pad or left stick moves a glowing highlight between buttons, cards, sliders and route
  stops. **A** select, **B** back, **LB / RB** switch tabs, right stick scrolls. It only ever lands on
  things you can actually press, never on anything hidden behind a pop-up.
- **Sliders and lists:** sliders move with left / right; drop-down lists open with A and scroll with the
  D-pad.
- **On-screen keyboard** for callsigns, names and join keys: A types, X deletes, Y space, Menu done.
- **Story pages:** A turns the page, B skips.
- **Battle:** D-pad = the four orders, **Y** pause, **Menu** pause menu, **X** use an item, **LB / RB**
  speed, right stick moves the camera, **LT / RT** zoom, **View** auto camera. **Focus Fire:** the D-pad
  hops between enemy ships, A fires, B cancels.
- **Deployment, the Conquest map and the route chart:** left stick pointer (hold A to drag ships), the
  D-pad jumps between buttons, worlds and stops, the right stick pans.
- **Pull the controller mid-battle** and the battle pauses with a message until it's back.
- **Xbox button prompts** along the top change with each screen and follow your button mapping.
- **Customise it** in Settings → Controls → CONTROLLER: remap every button (taking a used one swaps the
  two), choose which order sits on each D-pad direction, stick dead zone, pointer speed, camera pan
  speed, invert camera, rumble on/off and strength, prompts on/off, and a one-press reset.

**Also new since qa-2026.12.9** (from qa-2026.12.10)
- **Photo mode:** press **F4** in a single-player battle (or PHOTO MODE in the pause menu). The battle
  freezes and the HUD hides. Move with WASD, the arrow keys, a mouse drag or the right stick, and zoom
  with the wheel. **F** changes the filter (Natural, Vivid, Noir, Cinematic), **L** adds letterbox bars,
  **V** a vignette, **H** hides the panel, and **Enter** takes the picture. Pictures save to
  `Pictures\Nebula Clash`.
- **Queued orders:** press an order in its last 1.5 seconds of cooldown and it shows **QUEUED**, then
  fires the moment it's ready. Press it again to cancel. Focus Fire queues on the ship under your mouse.
- **Off-screen arrows:** when your flagship or your Focus Fire target is off screen, an arrow at the
  screen edge points to it. Click the arrow to look. (Settings → Gameplay → Edge arrows.)
- **Smoother screen shake:** big blasts now sway and roll the camera smoothly instead of jittering, and
  small hits barely move it. New **Shake strength** slider (0–150%) in Graphics and Accessibility.
  Shake no longer has any effect on how a battle plays out.
- **Controller rumble:** blasts near the camera, flagship moments, hits on your flagship and orders buzz
  the controller (only once you've used one this session). Settings → Controls: Rumble on/off and strength.
- **Frame-rate cap and V-Sync:** Settings → Graphics: Unlimited, 30 (battery saver), 60, 120 or 144 fps,
  plus V-Sync. Good for a Steam Deck or laptop; battles play out the same at any frame rate.
- **Vignette switch:** the darkened screen edges now have their own switch in Settings → Graphics
  (on by default, same look as before).
- **No first-time effect stutter:** every visual effect is prepared behind the launch splash, so the first
  black hole, photo filter or colour-blind filter no longer causes a hitch in the middle of a battle.
- **Fix:** turning off **Chromatic aberration** now really removes the colour fringing on big hits.
- **Behind the scenes:** a build can't be packaged unless every script compiles, old saves still load and
  battles still play out exactly as before. The speed tests now report the slowest frames, not just the
  average.

**Cruiser Defense** (added in qa-2026.12.4: main menu, or ONLINE PLAY → CRUISER DEFENSE)
- 1 to 6 allied fleets (you, bots, or friends online) hold the line against **50 waves**.
- Pick a flagship: **Battlecruiser**, **Strike Carrier** or **Command Destroyer**.
- After every wave, pick **1 of 5 upgrade cards**. Trade stations come by every few waves.
- Each ally adds 15% more enemies and 2.5% enemy hull, shields and damage. Big teams: try HARD or BRUTAL.

**Known limits**
- Nebula Conquest is single-player only for now; online is coming next.
- Internet play needs the host's router to open UDP port 24680 (most do it automatically). Otherwise,
  forward that port or play on the same network.

# Nebula Clash — friends QA build

Neon space battles between auto-piloted fleets. You build the fleet and pick the upgrades; then you watch it fight.
This is a **private preview for friends and family testers**. Please don't share the link around. The real
release is coming to Steam.

## Download

Go to **[Releases](../../releases/latest)** and pick one:

| File | What it is |
|---|---|
| `NebulaClash-QA-Setup.exe` | **Installer (easiest).** Run it and click Install. No admin rights needed. Adds Desktop and Start-menu shortcuts. |
| `NebulaClash-QA-Portable.zip` | No install. Unzip anywhere and double-click `Nebula Clash.exe`. |

Windows 10 or 11 (64-bit). If Windows says **"Windows protected your PC"**, click **More info → Run anyway**
(the test build isn't code-signed yet).

## Play together online

Main menu → **ONLINE DUEL**. One player **hosts**, the others **join** with the host's key (`NC-XXXXX-XXXXX`).
Up to 10 players and bots.

- **Host:** press HOST, send your friends the **INTERNET KEY** (or the **SAME-NETWORK KEY** for people on your
  Wi-Fi), set the rules, and press START MATCH when everyone is READY. If Windows asks about network
  access, click **Allow access**.
- **Join:** paste the key, press JOIN, pick your empire colour (and team), and press READY.
- Everyone needs the **same build** (shown on the main menu).
- Can't connect with the internet key? The host's router didn't open the game's port by itself. Forward
  **UDP port 24680** to the host's PC, or play on the same network. (The Steam release will connect through Steam.)

**Custom Battle:** free-for-all or teams, up to 10 rounds. Before each round there's a store with random
upgrade offers (paid rerolls), ships to buy, and credits to save. Every fleet then fights in one battle, and you earn points for your place.
The champion takes the podium at the end.

## Report bugs

Press **F12** at the moment something goes wrong. The game saves a screenshot, its log and system info to
`Documents\Nebula Clash QA Reports\<date>` and opens that folder. Add a line to `report.txt` about what
happened, zip the folder, and send it over.

Worth reporting: crashes, freezes, anything that looks wrong, connection problems (say which key you used),
low frame rate (with your PC specs), and anything confusing or boring.

## Updates

New test builds appear under Releases. Download the newest one and install over the old version; your saves
are kept.

# Paparazzi: FiveM photographer job for Qbox, QBCore and ESX

> **This is the documentation of Paparazzi 1.2.1, a paid script. The script itself is not in this repository.**

**[▶ Take the photo in your browser](https://z27mohammed.github.io/cedar-demos/paparazzi/)**, nothing to install, no account.

[![Viewfinder, tips board and gallery of Paparazzi](media/demo.gif)](https://z27mohammed.github.io/cedar-demos/paparazzi/)

*UI renders. The backdrops are drawn and are not game screenshots.*

**Get it:** [Paparazzi in our shop](https://cedarscripts.gumroad.com/l/cdr-paparazzi), €17.99, one key per server, updates included. Questions before you buy: [Discord](https://discord.gg/N7MJxzhPAS).

**[Watch the film on YouTube](https://youtu.be/LdhDZkJegWc)**: the real interface on 3D renders.

Pick up a tip at the gossip desk, find the celebrity before the lead goes cold, and get the shot without getting caught by the bodyguards. Sell clean photos to the desk for money and reputation, or take the scandal shots to an anonymous buyer for double the cash while the police get a tip-off.

**Frameworks:** Qbox · QBCore · ESX (with ox_inventory) · **Languages:** English · Italiano · العربية (full RTL UI) · Deutsch · Français · Español · Português (Brasil) · Türkçe · Polski · Nederlands
**Requires:** OneSync, ox_lib, oxmysql, ox_inventory or qb-inventory · optional ox_target (falls back to [E] prompts), ps-dispatch / cd_dispatch / qs-dispatch

German, French, Spanish, Brazilian Portuguese, Turkish, Polish and Dutch are new. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS).

## Features
- **Tips board**: 4 live leads that rotate. 12 fictional celebrities in 3 tiers (C/B/A-list); A-list leads unlock with reputation
- **Stake-outs**: 8 locations (one private villa = trespassing), 9 scene scripts (stroll, phone call, fans, secret date, shopping, car arrival, argument, shady deal, drunk night out) played by server-spawned peds, synced for everyone
- **Money moments**: secret kiss, envelope hand-off, stumble, shove, tantrum, wave: catch one in frame for up to 2x the price
- **Camera**: first-person viewfinder with zoom, hold-to-focus, rule-of-thirds grid and a live framing score (centre, size, face, steadiness, line of sight). Telephoto lens for long shots
- **Bodyguards** (B/A-list): warn, shove (or fight, configurable) and make the celebrity leave if you get too close
- **Selling**: exclusives pay +50%, every later sale of the same lead pays less. Scandal shots can go to an anonymous buyer (2x, rep penalty, police tip-off chance; the buyer moves every day)
- **Crews** of up to 3 that share leads and split sales evenly
- **Progression**: 5 reputation levels (more SD space, better prices, A-list access), weekly front-page leaderboard
- **Server-authoritative**: leads, scenes, moments, distances, cooldowns, shot caps, prices and payouts are checked on the server
- Open: `config.lua`, `data/celebs.lua` (add celebrities, spots, moments), `bridge/`, `locales/`

## Install
1. OneSync must be on (it is on every modern server).
2. `ensure cdr_paparazzi` after ox_lib, oxmysql and your inventory. SQL tables are created automatically.
3. Language: `setr ox:locale "en"` (or `it`, `ar`, `de`, `fr`, `es`, `pt-br`, `tr`, `pl`, `nl`).
4. Items: copy `images/*.png` to `ox_inventory/web/images/` and add to ox_inventory `data/items.lua`:
```lua
['pap_camera'] = { label = 'Press Camera', weight = 1200, stack = false, close = true },
['pap_telephoto'] = { label = 'Telephoto Lens', weight = 900, stack = false, close = false },
```
qb-inventory: copy `images/*.png` to `qb-inventory/html/images/` and add to `qb-core/shared/items.lua`:
```lua
pap_camera = { name = 'pap_camera', label = 'Press Camera', weight = 1200, type = 'item', image = 'pap_camera.png', unique = true, useable = true, shouldClose = true, description = 'Use it to frame celebrities' },
pap_telephoto = { name = 'pap_telephoto', label = 'Telephoto Lens', weight = 900, type = 'item', image = 'pap_telephoto.png', unique = true, useable = false, shouldClose = false, description = 'More zoom for the press camera' },
```
Both items are sold at the desk (prices in `Config.Desk.shop`).

## How to play
1. Go to the **LS Gossip Desk** (blip). Buy a camera, open the tips board, take a lead.
2. Drive to the marked area and look for the celebrity (the area is not the exact spot).
3. Use the camera (inventory or `/papcam`): **LMB** shoot · **RMB** hold to focus · **wheel** zoom · **X / Esc** put it away.
4. Back at the desk: open the gallery, pick your best shots, sell.

## Config highlights
- `Config.Leads`: how many leads, how long they last, spawn/despawn distance, scene length
- `Config.Camera`: zoom range, max shot distance, cooldown, shots per scene, SD capacity per level, `hintMoments`
- `Config.Price` / `Config.Score`: price curve, exclusive bonus, repeat decay, minimum score
- `Config.Guards`: watch distance, warn/shove/flee timings, `attack = true` for guards that fight
- `Config.Buyer`: multiplier, police chance, rep penalty, daily locations
- `Config.Desk.coords`, `Config.Buyer.locations`, `Data.Spots`: move them anywhere (MLO-friendly)

## For developers
Server exports: `exports.cdr_paparazzi:GetRep(src)` → xp, level · `exports.cdr_paparazzi:AddRep(src, amount)`.
Police alerts go through `bridge/client.lua` (ps-dispatch, cd_dispatch, qs-dispatch, or a built-in fallback for on-duty police).

## Admin / debug (`Config.Debug = true` only)
- `/pap_spotcheck <spotId>`: teleport to a spot to check its coordinates
- `/pap_desk`: open the desk menu anywhere

## FiveM for GTAV Enhanced
The server side starts and passes our self-tests on FiveM for GTAV Enhanced (server build 182) with Qbox. The part that runs on the player's PC has not been tried there yet. Qbox needs ox_inventory 2.48.3 or newer there.

## Changelog
- **1.2.1**: The licence check finds our server also after it has moved. Please update before 13 January 2027: older versions cannot confirm a key after that. Nothing else has changed, your key and your `config.lua` stay the same.
- **1.2.0**: Seven new languages: Deutsch, Français, Español, Português (Brasil), Türkçe, Polski, Nederlands. Set them with `setr ox:locale`, for example `"de"` or `"pt-br"`. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS). Prices are written the way the language does it: $1.250 in Italian and German.
  When the server did not answer once, the [E] at the buyer stopped working, and buttons in the gallery stayed grey. The player now gets a message and can try again. A camera that cannot be loaded no longer stays half open, and two quick presses open only one.
  After `restart ox_target` you can talk to the people again at once. Before, you had to walk 100 m away first.
  The scroll bar matches the panel.
- **1.1.5**: FiveM for GTAV Enhanced gives the id of a player who left to the next one who joins. If somebody left in the middle of a sale, that next player could get the money or a crew share, and he could end up as the leader of a crew he never asked for. The script now checks who it is before it pays, and invitations of a player who left are gone.
  A scene goes on when the player who was directing it leaves and the next one gets his id.
  If the licence server never answers a request, the script now stops waiting after 15 seconds and asks again. Before, it waited without end and stayed idle.
- **1.1.4**: police alerts in ps-dispatch now show code 10-31 and the description (before: 10-80 and only the title); `qs-dispatch` works.
- **1.1.3**: photos that are too weak to sell can be deleted from the SD card.
- **1.1.2**: player names with special characters can no longer load pictures or turn into links in menus, dialogs and notifications.

## Licence key
The licence key comes with your purchase. Put `set cdr_license_key "KEY"` in your server.cfg **before** `ensure cdr_paparazzi` (use `set`, not `setr`). One key per server. If you run several of our scripts you can use one key per resource with `set cdr_license_key_<resource> "KEY"`. The script validates the key online when it starts; without a valid key it prints a message and stops. If our licence server cannot be reached, a key that was confirmed on your server in the last 14 days keeps working. The server needs outbound HTTPS. The script reads the current address of our licence server from a small file on GitHub (`raw.githubusercontent.com`, or `z27mohammed.github.io` if that fails), so GitHub sees the IP address of your game server, but never your key. Problems: https://discord.gg/N7MJxzhPAS (terms: LICENSE.txt in the download).

## Italiano
Segui una soffiata, trova la celebrità, metti a fuoco e cogli il momento. Poi vendi le foto. Per server FiveM con Qbox, QBCore o ESX. Interfaccia in italiano. **[Provalo nel browser](https://z27mohammed.github.io/cedar-demos/paparazzi/it/)**

## العربية
<div dir="rtl">

اتبع خبراً، واعثر على النجم، واضبط التركيز والتقط اللحظة، ثم بع الصور. لسيرفرات FiveM مع Qbox أو QBCore أو ESX. الواجهة بالعربية ومن اليمين إلى اليسار. **[جرّبه في متصفحك](https://z27mohammed.github.io/cedar-demos/paparazzi/ar/)**

</div>

## More from Cedar Scripts
All demos: https://z27mohammed.github.io/cedar-demos/ · Free scripts: [cdr_hud](https://github.com/z27mohammed/cdr_hud), [cdr_deathscreen](https://github.com/z27mohammed/cdr_deathscreen), [cdr_busking](https://github.com/z27mohammed/cdr_busking), [cdr_loading](https://github.com/z27mohammed/cdr_loading), [cdr_fireworks](https://github.com/z27mohammed/cdr_fireworks), [cdr_skyline](https://github.com/z27mohammed/cdr_skyline), [cdr_pocket](https://github.com/z27mohammed/cdr_pocket), [cdr_chat](https://github.com/z27mohammed/cdr_chat), [cdr_boombox](https://github.com/z27mohammed/cdr_boombox), [cdr_chess](https://github.com/z27mohammed/cdr_chess)

Text and pictures © Cedar Scripts. The code examples may be used freely in your own scripts.

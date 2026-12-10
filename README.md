# Patang Baazi

An original HTML5 kite-fighting arcade game set over pink rooftops, from a sunny afternoon into a lantern-lit night. Single file, works on desktop and mobile. English by default, with an EN / हिं switch on the menu for Hindi.

## Modes
- **Khula aasmaan (endless):** Aasaan / Normal / Mushkil, separate best score for each. The sky turns from day to sunset to night (stars, moon, floating kandeel lanterns).
- **Mission:** 7 missions that unlock one by one — cut kites against the clock, never drop below the red line, build a x5 combo, beat the Ustaad boss, survive a crow attack, fly in the rain, and a night double-boss fight.
- **Aaj ka challenge (daily):** everyone gets the same seeded wind, kites and crows for the day; your daily best is saved.

## How to play
- **Desktop:** steer with the mouse or arrow keys / WASD. Hold the mouse button or **Space** to *kheench* (pull).
- **Mobile:** drag anywhere to steer; hold the **Kheench** button at bottom-left to pull.
- *Kheench* makes cuts surer and hits the boss faster but drags the kite down; letting go gives *dheel* and the kite rises.
- Cross a rival kite's **string** to cut it ("Kaate!"). The big **Ustaad ki patang** needs 3 pech hits.
- Stay above the red dashed line; wind and rain push and sink the kite.
- Dodge crows, the chasing **cheel** (eagle) and direct collisions.
- Power-ups: heart (+1 life), golden star (x2 points), shield, magnet (cuts nearby strings), clock (slows everything).

## Look and sound
- Unlockable kite designs by total kites cut: Laal-peela, Tiranga, Mor pankh, Raat ki rani, Sunehri.
- Generated dhol + flute background music, cut whistles, "Kaate!" / "Wo kaata!" voice (browser speech), vibration on phones.
- Sound button cycles: music + effects → effects only → off. P / Esc pauses.

## CrazyGames SDK
The game includes the CrazyGames HTML5 SDK v3: loading and gameplay start/stop events, a midgame ad only between games, an optional rewarded ad for one extra life, happytime on a boss kill or a beaten record, and it honours the platform's mute setting. On CrazyGames it starts straight into gameplay. Anywhere else (GitHub Pages, local file) the SDK is simply skipped and there are no ads.

## Run
Open `index.html` in any browser, or play it on GitHub Pages: https://im-njk.github.io/patang-baazi/index.html

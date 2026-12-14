# LAST LIFT

A zombie survival game in one HTML file. Play alone or with a partner. No install, no account.

Play: https://atalha1.github.io/last-lift/

- Survive until the boss arrives (5, 10 or 15 minutes, your choice), kill it, take the lift. Or stay for Overtime and gamble the gold.
- You only move. The gun and the gadgets aim and fire by themselves.
- Evolve weapons: every weapon names one stat it needs. Carry that stat, reach level 5, and the next Access Card evolves it.
- Two maps (DOWNTOWN, THE DOCKS), six mini bosses (four per run), one boss with three phases.
- LUCKY CRATE: spend gold on a spin for a skin. Skins only change how you look.
- Gold, the Armory, operators, challenges and the Threat ladder are saved in your browser.
- Phone: landscape. Add the page to your home screen to play it full screen.

## Co-op (2 players)

Main menu, CO-OP. One player taps HOST A GAME and gets a 4-letter room code (or sends the invite link).
The other taps JOIN A GAME and types the code. Both pick an operator and a gun, the guest taps READY, the host taps DEPLOY.

How it works: the two phones talk straight to each other (WebRTC). There is no game server. A free public matchmaker
(PeerJS, 0.peerjs.com) only introduces the two phones; `peerjs.min.js` in this folder is that library.
Single player and co-op are the same file, so every fix and balance change applies to both.

If a room will not connect: both phones need internet, both need the same game version (reload the page), and some mobile
networks block direct connections. Try the same Wi-Fi first.

## Versions

Current version: v8.7 (fix: Access Cards no longer turn into POWER / VITALITY when one upgrade is left unfinished, which let a long Overtime stack VITALITY into the millions of health; zombies under constant fire blink white instead of staying white). v8.6 (CO-OP FOR THREE: a room now takes two or three players. The host is the hub: each friend has one line to the host, the host passes each player's moves and build on to the other. The horde, bosses and shared level scale with the team; if one friend drops or leaves, the other two play on). v8.5 (SHOP: spin ten skins at once, copies pay back gold by rarity; BLACK MARKET: one-run boosts, a Bounty Contract that doubles a winning run's gold, and bullet tracer colours). v8.4 (six mini bosses that each fight differently, four drawn per run, and a boss with three phases; a second map, THE DOCKS, and a start point drawn per run; the camera follows you to the edge of the map and corner panels fade when you walk under them; the co-op lobby shows what every gun and operator does; LUCKY CRATE: spend gold on a spin for one of 16 skins; simpler evolution hints; rebalance of the weak gadgets, Glass Cannon and tank builds). v8.3 (phone: a thumb anywhere on the screen moves you; SETTINGS > RIGHT THUMB AIMS brings back manual aiming). v8.2 (gentler Threat ladder: x1.15 health and x1.06 damage per step; mini-boss waves never overlap; regen pauses 1.5 s after a hit). v8.1 (a loaded save code now replaces the save instead of mixing into it, so a fresh-start code works). v8 (run recorder and RUN STATS screen: damage by weapon for both players, a copyable run report; rebalance: hard runs fade in, the horde compounds late, standing still in a pack kills). v7.3 (co-op weapon cards show which stat evolves them). v7.2 (co-op: no more false "partner is choosing" freezes, Access Cards open only with a team level-up, the fastest message server is picked). v7.1 added the message-server route for when no direct path opens (both on mobile data). Before that, v7 (co-op rebuilt for phones on two different networks: one hold for both players, a shared level, call-back after a dropped line).
Older versions stay playable: https://atalha1.github.io/last-lift/v8.6/, https://atalha1.github.io/last-lift/v8.5/, https://atalha1.github.io/last-lift/v8.4/, https://atalha1.github.io/last-lift/v8.3/, https://atalha1.github.io/last-lift/v8.2/, https://atalha1.github.io/last-lift/v8.1/, https://atalha1.github.io/last-lift/v8/, https://atalha1.github.io/last-lift/v7.3/, https://atalha1.github.io/last-lift/v7.2/, https://atalha1.github.io/last-lift/v7.1/, https://atalha1.github.io/last-lift/v7/, https://atalha1.github.io/last-lift/v6/ (same save as v7), https://atalha1.github.io/last-lift/v5/ and https://atalha1.github.io/last-lift/v4/

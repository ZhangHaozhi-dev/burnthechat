# 🔥 BurnTheChat

**Burn the group chat before it burns you.**

A 60-second arcade game built with the [PlayCanvas](https://playcanvas.com) engine for the **Code Olympics Winter Championship 2026** (Freestyle discipline).

▶️ **Play it live:** https://zhanghaozhi-dev.github.io/burnthechat/

No install, no login — open the link and strike the match.

## The idea

Everyone knows the family group chat: 247 people, 999+ unread, a 4-minute voice note, the same blessing image forwarded eleven times, and one genuinely important pinned message buried under the stickers.

BurnTheChat turns that everyday chaos into a reflex game. Messages flood in faster and faster. You tap to burn the spam — but the green pinned messages must survive.

## How to play

- 🔥 **Tap / click a message** to burn it. Chain burns to raise your combo multiplier (every 5 combo = +1×).
- 📌 **Never burn green pinned messages.** Let them archive themselves after a few seconds for **+30**. Burning one costs **−50 points and −3 seconds**.
- 🟣 **Purple memes** need **two taps** — the first one only cracks them.
- ⭐ **Golden messages** (someone actually said something useful!) give **+3 seconds**.
- 🌡️ Burning fills the **heat meter**. When it maxes out you enter **Inferno** mode: 5 seconds of double points.
- 📥 If the inbox reaches **9 messages**, it overflows and the chat wins.
- ⌨️ Press **Space** to burn the oldest burnable message (or to start / restart).

Survive the full 60 seconds for the trophy. Your best score is saved locally.

## Tech

- **[PlayCanvas](https://playcanvas.com) engine (v1.73, via CDN)** renders the live 3D scene behind the chat: floating chat blocks, rising embers, a flickering fire light, and a particle burst every time you burn a message. Camera sway and burst intensity react to your combo.
- Plain HTML/CSS/JavaScript for the chat UI and game logic — the whole game is a single `index.html`, no build step.
- WebAudio-synthesised crackle and chime sounds (mutable), `localStorage` best score.
- Fully playable with mouse or touch; responsive down to phone screens. If WebGL is unavailable, the game still runs without the 3D backdrop.

## Run it yourself

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Credits

Made by **Ethan Zhang** (solo) during Code Olympics Winter Championship 2026, 18–21 December 2026. PlayCanvas is an open-source engine by PlayCanvas / Snap Inc.; loaded from the jsDelivr CDN.


## AI tools

In the spirit of the brief's disclosure rule: this project was built during the event window with the help of an AI coding assistant (Muse), used for game design, writing the HTML/CSS/JavaScript and PlayCanvas scene code, and drafting this README. The concept, direction and final submission are Ethan Zhang's. No pre-existing code was reused; everything in this repository was created after kickoff (December 18, 18:00 UTC), on December 20, 2026.

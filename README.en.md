# 8-Ball Pool Online 🎱

[繁體中文](README.md) | English

Current version: **v1.0.0**

**Play now: <https://smashcldew.github.io/pool_8ball/>** (interface in Traditional Chinese)

An 8-ball pool game that runs entirely in the browser and can be hosted on GitHub Pages. The host creates an **invite code**, a friend enters it, and the two browsers connect **peer to peer** over WebRTC (PeerJS). There is no backend server to run.

- 📱 Works on phones, tablets and computers (pull back to aim, release to shoot)
- 🤝 Play with an invite code or link, or take turns on one device
- ⚖️ Standard 8-ball rules: groups, fouls, ball in hand, winning and losing
- 🔒 The host judges the rules and rejects illegal moves from the opponent

## Host it yourself (GitHub Pages)

1. Create a GitHub repository (for example `pool`) and push these files:
   ```bash
   git remote add origin https://github.com/<your account>/pool.git
   git push -u origin main
   ```
2. In **Settings → Pages**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, then save.
3. After a minute or two it is available at `https://<your account>.github.io/pool/`.
4. Open it, create a room and send the invite code or link to a friend.

> It is a static site, so the free GitHub Pages plan is enough.

## Run locally

Opening it with `file://` works, but a small local server is recommended:

```bash
cd pool_8ball
python3 -m http.server 8000
# open http://localhost:8000 in a browser
```

To test a match on one computer, open two tabs: create a room in one, and open the `?room=CODE` link in the other.

## Controls

| Action | How |
| --- | --- |
| Aim / shoot | **Press and hold** on the table, pull **away** from the cue ball (further means harder), then release |
| Cancel the shot | Move back close before releasing, right-click, or press `Esc` |
| Ball in hand (after an opponent's foul) | Click an empty spot on the table to place the cue ball |

The white dashed line predicts the cue ball's path, and the yellow line shows where the object ball will go.

## Rules

- The first ball potted after the break decides whether you play **solids (1–7)** or **stripes (9–15)**.
- Potting your own ball lets you **continue**. Missing or fouling passes the turn.
- A **foul** (potting the cue ball, hitting nothing, or hitting the wrong ball first) gives the opponent ball in hand anywhere on the table.
- After clearing your 7 balls, legally potting the **8-ball** wins.
- Potting the 8-ball too early, or fouling on the shot that pots it, **loses the game**.
- If the 8-ball drops on the break, it is put back and nobody loses.
- This is a simplified version without called pockets or the four-balls-to-a-rail break rule.

## Connection notes

- **PeerJS's public cloud server** is only used to exchange connection details. Game data travels **directly between the two players**.
- **Why does it sometimes fail?** WebRTC has to get through the NAT or firewall on both sides, so success depends on the network and on timing. With STUN alone it can be hit and miss, especially on **campus and dormitory networks**. The free PeerJS server is also occasionally busy or slow to publish the host's ID.
- The game already **retries automatically** (up to 3 attempts), and the host replaces half-open connections with the newest one.
- **It only fails when one particular person hosts?** That is typical of strict NAT: the side behind it is hard to reach when hosting. **The fix is a working TURN relay.**
- For reliable connections, register for free at [dashboard.metered.ca](https://dashboard.metered.ca), create an app, and put its **subdomain** and **API key** into `METERED` at the top of `game.js`. The game then fetches the relay credentials itself:
  ```js
  const METERED = { subdomain: 'myapp', apiKey: 'abcd1234' };
  ```
  For your own or another TURN server, fill in the `TURN` array instead:
  ```js
  const TURN = [{ urls: 'turn:your-server:3478', username: '...', credential: '...' }];
  ```
- The host has to keep the page open while waiting. A message appears if the opponent disconnects.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure |
| `style.css` | Styles (dark, responsive, supports notched screens) |
| `engine.js` | Physics and 8-ball rules, independent of the display and testable on its own |
| `session.js` | Match flow and network sync (host authority, cheat protection) |
| `game.js` | Drawing, controls and the PeerJS connection |
| `test/engine.test.js` | Node unit tests for the engine and sync |

## Tests

```bash
node test/engine.test.js
```

Covers racking, a 400-shot random stress test (no NaN, nothing leaves the table, everything stops), physics, every rule branch, shot-by-shot sync between host and challenger, and cheat protection.

## Technical notes

- Simulation uses a fixed time step of 1/480 s, so both sides get matching results from the same input. The host's result is still final and is broadcast to correct the other side, which avoids accumulated error and cheating.
- No framework and no build step, just three `<script>` files. The only external dependency is PeerJS from a CDN.

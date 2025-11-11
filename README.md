# 🏃‍♂️ Run Vitalik Run  
> A Web3-themed endless runner built for **Remix.gg** using the **Farcade SDK + Remix SDK Bridge**  
> Developed by **Coinisan**

---

## 🎮 Overview
**Run Vitalik Run** is a fast-paced, crypto-inspired runner game made specifically for **Remix.gg**.  
You play as *Vitalik’s glowing Ethereum head*, dodging incoming **Bitcoin**, **Solana**, and **BNB** cubes to survive and score higher.  
Built natively with **HTML5 Canvas** and fully integrated **Remix + Farcade SDKs**.

---

## ✨ Features

### 🧩 SDK Integration
- Full support for **Remix SDK** + **Farcade SDK**
- Implements:
  - `game_ready`
  - `game_start`
  - `game_over`
  - `play_again`
  - `toggle_mute`
- Guarded SDK events prevent any “undefined remix” errors

### 🎮 Gameplay
- **Cross-Platform Controls:**
  - Tap or swipe (mobile)
  - WASD or Arrow Keys (desktop)
- **Dynamic Speed Scaling:**
  - Increases every 50 score points  
    (1.0x → 1.2x → 1.3x → 1.4x → ...)
- **Audio:**
  - Synthwave background soundtrack  
  - SFX for move, collision, and game over  
  - Subtle haptic feedback support

### ⚡ Performance
- Smooth 60 FPS loop using `requestAnimationFrame`
- Optimized collision detection and cleanup
- Safe guards for player state prevent JS runtime crashes

### 🧠 Visuals
- Futuristic cyberpunk + neon glow aesthetic  
- 3D-rendered crypto obstacles: BTC, SOL, and BNB  
- Vitalik’s glowing Ethereum head sprite  

---

## 🧩 Tech Stack

| Layer | Technology |
|:------|:------------|
| Engine | HTML5 Canvas + JavaScript |
| SDK Integration | `@farcade/game-sdk@0.2.1` |
| Remix Bridge | `@remixproject/plugin@0.3.5` |
| Styling | Pure CSS (radial gradients, glow filters) |
| Audio | HTML5 Audio API |
| Hosting | Remix.gg Platform |

---

## 🧱 File Structure

RunVitalikRun/
├── index.html → Main game file (SDK + gameplay)
├── assets/
│ ├── vitalik.png
│ ├── btc.png
│ ├── sol.png
│ ├── bnb.png
│ ├── bgm.mp3
│ └── sfx/
│ ├── move.mp3
│ ├── hit.mp3
│ └── gameover.mp3
└── README.md





---

## 🚀 Deployment (Remix.gg)

1. Upload your `index.html` to **Remix.gg → Upload Game**  
2. Add asset links using **Vercel blob URLs**  
3. Verify:
   - ✅ Farcade SDK integrated  
   - ✅ Remix SDK integrated  
   - ✅ Game works on both mobile & desktop  
4. Submit with the following note:
   > Added SDK integration, dynamic speed scaling, and cross-platform controls. Fully stable production build.

---

## 🧠 Example Core Loop

```js
function update(dt) {
  if (gameOver) return;
  lastSpawn += dt;
  if (lastSpawn > 1100) {
    spawnObstacle();
    lastSpawn = 0;
  }
  for (let o of obstacles) o.y += speed;
  obstacles = obstacles.filter(o => o.y < H + 100);
  for (let o of obstacles) {
    if (o.lane === player.lane && o.y + 80 > player.y && o.y < player.y + 60) {
      triggerGameOver();
      return;
    }
  }
  score += dt * 0.01;
  scoreEl.textContent = Math.floor(score);
}



🔌 SDK Bridge Example
// Remix SDK Safe Bridge
try {
  window.remix = new window.RemixClient();
  window.remix.emit("sdk_connected", { ok: true });
  setTimeout(() => window.remix.emit("game_ready", { status: "ready" }), 500);
} catch (e) {
  console.log("⚠️ Remix SDK not available, fallback mode");
}

// Farcade SDK
const info = await window.FarcadeSDK.singlePlayer.actions.ready();
window.FarcadeSDK.on("play_again", () => { resetGame(); startGame(); });
window.FarcadeSDK.singlePlayer.actions.gameOver({ score });



🔊 Audio References

| Event            | File                                                                                                                                                                                 |
| :--------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Move             | [Move Sound](https://lqy3lriiybxcejon.public.blob.vercel-storage.com/c9e5946b-9830-4a7e-81a0-e5b1dfadd119/her%20kutuyu%20ge%C3%A7ince-M5PELCJNMPBDOwtUOrkNguAiNkpuFh.mp3?FzEX)       |
| Hit              | [Collision Sound](https://lqy3lriiybxcejon.public.blob.vercel-storage.com/c9e5946b-9830-4a7e-81a0-e5b1dfadd119/kuttuya%20%C3%A7arp%C4%B1nca-834TeX2rE4Vu9j4KziffK1EpLt3A0d.mp3?GPhn) |
| Game Over        | [Game Over Sound](https://lqy3lriiybxcejon.public.blob.vercel-storage.com/c9e5946b-9830-4a7e-81a0-e5b1dfadd119/game%20over-KDBSFFtp2gGNFbbjELxqb33EulzGWc.mp3?nGZZ)                  |
| Background Music | [Synthwave Track](https://remix.gg/blob/c9e5946b-9830-4a7e-81a0-e5b1dfadd119/oyun%20i%C3%A7in%20m%C3%BCzik-t7PPn9UYHp8dtNTchC3knfbxUHEHQf.mp3?4eKK)                                  |


👨‍💻 Credits
Concept & Code: Coinisan
Design & 3D Assets: Custom rendered (Vitalik + Crypto Blocks)
Music: Synthwave Base
Platform: Remix.gg



🧠 Developer Notes

This project was part of Coinisan’s Web3 × Gaming × AI series — blending blockchain culture with interactive gameplay.
Next up: the next Remix-based mini-game (Phase 2).
Stay tuned ...<img width="1024" height="1536" alt="vitalik" src="https://github.com/user-attachments/assets/01d5ea8e-feda-4736-a59d-af0c76237dbf" />


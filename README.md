# Bot Dialogue Game

日本語はこちら: [README.ja.md](README.ja.md)

This browser game lets AI characters freely explore a 2D map and converse with the player and one another. Characters gather resources, grow crops, craft recipes, construct buildings, and trade in a shared market economy.

It supports both **serverless mode on GitHub Pages** and a **local server mode** for higher-quality, higher-performance AI and speech models.

---

## Features

- **Serverless mode on GitHub Pages**
  - Open the static site and the browser runs **Hugging Face Transformers.js v3** through Web Workers with WebGPU or WASM.
  - **Hugging Face ONNX model:** `onnx-community/Qwen2.5-0.5B-Instruct`
  - **WebGPU:** `q4` quantization with FP32 compute
  - **WASM:** `q8` quantization with automatic self-test switching
  - Models are cached in the browser. No server, API key, or Hugging Face token is required.
  - **ZEN-TTS v1.4.0** runs in a dedicated Web Worker with WebGPU or CPU WASM SIMD. Its 44.1 kHz NSF decoder supports the `marine`, `hashiro`, and `kikka` voice styles and dynamically varies Japanese speech prosody based on dialogue and sentence endings.
- **Local high-quality mode (`server.py` / `Start.bat`)**
  - The game connects to `http://127.0.0.1:8765`.
  - **Google Gemma 3 4B Instruct:** `unsloth/gemma-3-4b-it-GGUF`, `Q4_K_M`
  - **Style-Bert-VITS2 JP-Extra:** Amitaro, `jvnv-M1-jp`, and `jvnv-F2-jp`
- **Full market economy**
  - **Alice** (market trading), **Bob** (building investment), **Carol** (farming and cooking), and the **Player** compete for the highest total assets or the highest town level.
  - Gather resources, grow eight crop types through stages 0-3, cook six recipes, construct buildings, trade 18 resource, crop, and recipe products, and develop the town from level 0 to 5.
  - Win by reaching `150 coins` in total assets or town level `5`.
  - Alice, Bob, and Carol remember a personal winning strategy and periodically ask the LLM to revise it based on rank, market prices, inventory, buildings, and farmland.
  - Crops, cooked dishes, and town progression do not generate fixed coin rewards. List resources, crops, or dishes on the **trade board (`T`)** at a chosen price; coins are exchanged only when a trade succeeds.
- **Four maps:** `Central Plaza`, `Shopping Street`, `Forest Hamlet`, and `Farm Riverside`, selectable from the top of the screen.

---

## How to Play

### Option 1: Serverless GitHub Pages

**Play URL:** [https://kikansha-Tomasu.github.io/bot-dialogue-game/](https://kikansha-Tomasu.github.io/bot-dialogue-game/)

1. In the GitHub repository, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. `.github/workflows/pages.yml` then deploys the static site automatically.
2. Open the published GitHub Pages URL in a browser (Chrome or Edge is recommended, especially for WebGPU).
   - The first run downloads Hugging Face models into the browser cache. Loading progress appears at the upper left as `⏳ HF AI読込 XX%`, and play continues during loading.

### Option 2: Local Gemma 3 4B and Style-Bert-VITS2

1. Install Python 3.12 and dependencies: `pip install -r requirements.txt`.
2. Double-click `起動.bat`, or run `python server.py`.
   - `.env` and `HF_TOKEN` are not required. The public Hugging Face GGUF and Style-Bert-VITS2 models download automatically.
3. Open `http://127.0.0.1:8765`.

---

## Hugging Face AI Models

| Mode | LLM (conversation and decisions) | Speech (TTS) | Server / Cost |
|---|---|---|---|
| **GitHub Pages (serverless)** | `onnx-community/Qwen2.5-0.5B-Instruct` (WebGPU `q4` / WASM `q8` with automatic switching) | **ZEN-TTS v1.4.0** (44.1 kHz, emotion, WebGPU / WASM SIMD)<br>`marine` (Alice), `hashiro` (Bob), `kikka` (Carol) | No server, free |
| **Local server (`server.py`)** | `unsloth/gemma-3-4b-it-GGUF` (Google Gemma 3 4B `Q4_K_M`) | `litagin/sbv2_amitaro` (Alice)<br>`litagin/style_bert_vits2_jvnv` (Bob `M1` / Carol `F2`) | Free on local PC, no API quota |

---

## Controls

Game keys are automatically disabled while chat fields or form inputs are active, including during Japanese IME composition.

| Key | Action |
|------|--------|
| `WASD` / Arrow keys | Move the player. Slide along buildings, forests, and ponds. |
| `E` | Gather a nearby resource or harvest a ready crop from your own plot. |
| `B` | Open or close the building menu. Cancel placement while building. |
| `U` | Open or close town development, farming, cooking, upgrades, and avatar panels. |
| `T` | Open or close the trade board. |
| `I` | Open or close inventory and the rival total-assets ranking. |
| `Esc` | Close the open panel or cancel building placement. |

---

## Project Structure

```text
Bot Dialogue Game/
├── index.html                        ← Entry HTML with relative static-path support
├── colors.js                         ← Color palette definitions
├── .nojekyll                         ← GitHub Pages static-serving marker
├── .github/workflows/pages.yml       ← GitHub Pages deployment workflow
├── css/style.css                     ← UI and accessibility styles
├── js/
│   ├── hf-browser-worker.js          ← Serverless Hugging Face Transformers.js web worker
│   ├── hf-tts-worker.js              ← Serverless ZEN-TTS 44.1 kHz speech web worker
│   ├── api.js                        ← Hugging Face client for local/browser switching
│   ├── tts.js                        ← Speech manager for Style-Bert-VITS2 and browser TTS
│   ├── config.js                     ← Game and character configuration
│   ├── resources.js                  ← Resource nodes and accessible rendering
│   ├── inventory.js                  ← Inventory and total-assets valuation
│   ├── buildings.js                  ← Building placement and automatic production
│   ├── trade.js                      ← Matching exchange, charts, and technical indicators
│   ├── pathfinding.js                ← Collision and eight-direction A* pathfinding
│   ├── farming.js                    ← Eight-crop progression and six recipes
│   ├── progression.js                ← Town levels 0-5, upgrades, avatars, and win checks
│   ├── storage.js                    ← Automatic localStorage save and restore
│   ├── characters.js                 ← Character movement, A* follow behavior, and animation
│   ├── map.js                        ← Tile map, town progression layers, and farms
│   ├── chat.js                       ← Chat history, mentions, and XSS protection
│   ├── ai-brain.js                   ← Autonomous AI, persistent HF reconnection, and offline replies
│   └── game.js                       ← Main loop, HUD, and UI controls
├── characters/                       ← Character and animal avatar sprites
├── map-assets/                       ← Tile maps, buildings, crops, and town assets
├── server.py                         ← Optional local high-quality server
├── 起動.bat                           ← Optional Windows local-server launcher
└── tests/
    ├── test_server.py                ← Server and security unit tests
    └── game_logic.test.mjs           ← Game logic and serverless behavior tests
```

---

## Running Tests

```bash
# Python server and security tests
python -m unittest discover -s tests -v

# Node.js game logic and serverless behavior tests (Node 20+)
node --test tests/game_logic.test.mjs
```

---

## Credits

- Speech synthesis: ZEN-TTS ([https://zenryokukikai.com](https://zenryokukikai.com))

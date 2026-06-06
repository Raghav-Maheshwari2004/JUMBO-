# J.U.M.B.O 2.0 (Json-backed Universal Multimodal Bot with Optimized latency)
**The Ultimate Autonomous Desktop AI Assistant**

JUMBO 2.0 represents a paradigm shift in how we interact with personal AI. Moving beyond standard text-based LLMs and simple voice chatbots, JUMBO is designed as a fully autonomous, vision-enabled, persistent intelligence that lives on your Windows machine. It does not just speak to you; it can physically control your computer, see your screen, remember your life details permanently, and visually represent its "brain" through a stunning, real-time glassmorphic Heads-Up Display (HUD).

---

## 🏗️ 1. Complete System Architecture

JUMBO operates on a strictly decoupled, dual-node architecture connected entirely through ultra-low latency WebRTC Data Channels.

### The Brain (Python Backend)
The backend is a lightweight, asynchronous Python application powered by the `livekit-agents` framework. Instead of polling REST APIs and dealing with HTTP overhead, the Brain establishes a persistent WebSocket/WebRTC connection to LiveKit Cloud. It uses the `google.realtime` plugin to stream raw audio bytes directly into the Gemini 1.5 Realtime API, achieving sub-300ms conversational latency. The backend is also responsible for executing all local OS side-effects (opening apps, moving the mouse, taking screenshots).

### The HUD (Next.js Frontend)
The frontend is built on Next.js 14 using the App Router. It acts as the visual manifestation of JUMBO. It connects to the exact same LiveKit Room as the Python backend. The frontend handles zero AI logic; instead, it is a purely reactive UI that listens for synchronous DataChannel packets broadcasted by the Python backend. This allows JUMBO to "push" data, UI updates, and memory nodes to the screen instantly.

---

## 🛠️ 2. Comprehensive Library Breakdown

### A. Python Backend Libraries

#### Core Connectivity & AI
* **`livekit-agents` & `livekit-plugins-google`**: The absolute core of the backend. LiveKit provides the WebRTC infrastructure. The Google plugin wraps the Gemini Multimodal Live API. This allows JUMBO to process voice interruptions natively. If you speak while he is speaking, the API automatically detects the voice activity, halts the TTS playback, and seamlessly listens to your new command.
* **`google-generativeai`**: While LiveKit handles the realtime voice, this library handles heavy REST-based multimodal tasks. We use this specifically for the "Eyes" feature. By passing high-resolution screenshots to Gemini 1.5 Pro via REST, we can bypass the realtime stream constraints and get hyper-accurate X/Y pixel coordinates for UI elements.

#### OS Automation ("Hands" & "Eyes")
* **`pyautogui`**: A pure-Python cross-platform GUI automation library. We use this to allow JUMBO to physically take control of your mouse (`pyautogui.click()`), type text on your behalf (`pyautogui.write()`), and trigger system-level keyboard shortcuts (`pyautogui.hotkey()`). 
* **`pillow` (PIL)**: Python Imaging Library. Required to process and format the raw screenshot byte data captured by `pyautogui` before it is dispatched to the Gemini Vision model.
* **`mss`**: An ultra-fast, ctypes-based screenshot library. Installed as an optional high-performance fallback for `pyautogui`'s native screenshot methods if multi-monitor setups cause tearing.

#### Utility Modules
* **`ddgs` (DuckDuckGoSearch)**: Provides unauthenticated, rate-limit resistant web scraping. When JUMBO needs real-time internet data, he uses this to scrape DuckDuckGo search results and summarize them.
* **`python-dotenv`**: Securely loads your `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, and `GEMINI_API_KEY` from your local `.env` file into `os.environ` so they are never hardcoded.
* **`subprocess` & `webbrowser`**: Built-in standard libraries. `subprocess.Popen("start calc")` is used to natively launch local Windows applications, while `webbrowser` is used to effortlessly pop open specific URLs or YouTube searches in your default browser.

### B. Next.js Frontend Libraries

* **`Next.js 14 (App Router)`**: Provides the robust foundation, server-side API routes (used for the token generator and memory reader), and the React Client Component architecture needed for the complex HUD.
* **`@livekit/components-react`**: A massive time-saver that provides pre-built WebRTC React context providers (`<LiveKitRoom>`). It handles microphone permissions, room state management, and provides the `<BarVisualizer>` component which algorithmically converts raw incoming audio frequencies into an aesthetic bouncing bar graph.

---

## 🧠 3. Advanced Feature Deep-Dive

### The Dynamic Neural Network Memory (`jumbo_memory.json`)
Unlike standard LLMs that lose context when the session ends, JUMBO has a persistent JSON-backed brain.
1. **Auto-Extraction**: JUMBO's system prompt strictly orders him to act as a proactive listener. If you randomly mention "My favorite movie is Iron Man", he will silently trigger a background tool called `save_memory`.
2. **Persistence**: The Python backend catches this tool call, opens `jumbo_memory.json`, and appends the fact.
3. **Visual Representation**: The backend then broadcasts a WebRTC `memory_update` event. The React frontend catches this event and spawns a physical, glowing red node in the center of the HTML5 Canvas.
4. **The Math**: The canvas runs a highly optimized `requestAnimationFrame` loop. Each memory node has a unique velocity vector (`vx`, `vy`) and bounces off the edges of the screen. We use the Pythagorean theorem (`Math.hypot`) to calculate the distance between all nodes. If two nodes get close to each other, a dynamic opacity line is drawn between them, simulating synaptic connections. The literal text of the memory is rendered directly onto the canvas using `ctx.fillText`.

### The Live Data Terminal & HUD Injection
JUMBO is not just an audio bot. When he wants to show you code, a search result, or a long summary, he uses the `display_on_hud` tool. 
1. He outputs a JSON payload: `{"type": "display_hud", "title": "Apollo 11", "content": "..."}`.
2. The Python backend uses `self.room.local_participant.publish_data()` to blast this JSON synchronously over the WebRTC Data Channel.
3. The React frontend's `SearchTerminal` component listens to `RoomEvent.DataReceived`, parses the JSON, and instantly renders a new glassmorphic card on the right side of your screen. 

### Sarcastic "Filler" Audio Directives
A common problem with autonomous agents is the "dead air" while the Python backend executes a slow task (like parsing a high-res screenshot or waiting for an app to open). To solve this, JUMBO is psychologically programmed with an "Attitude". His `SYSTEM_INSTRUCTION` mandates that *before* he triggers any long-running local tool, he must natively output a sarcastic, audible complaint (e.g., *"Oh joy, burning my CPU cycles for your manual labor..."*). This provides instantaneous UI/UX feedback while masking the latency of the actual tool execution.

---

## 📁 4. Directory Structure Breakdown

```text
JUMBO2.0/
├── agent.py                 # The master Python backend. Houses the Gemini LLM logic, tools, and LiveKit connection.
├── jumbo_memory.json        # The permanent, local JSON database of JUMBO's facts.
├── requirements.txt         # All Python dependencies.
├── .env                     # Your private API keys (NOT committed to git).
└── frontend/
    ├── package.json         # Node.js dependencies.
    └── app/
        ├── page.tsx         # The master React Client Component housing the entire HUD, Canvas, and LiveKit listeners.
        ├── globals.css      # The custom glassmorphic, CSS-variable-driven styling system.
        └── api/
            ├── token/route.ts   # Serverless route that mints secure LiveKit connection tokens.
            └── memory/route.ts  # Serverless route that allows the React HUD to read jumbo_memory.json on mount.
```

---

## 🚀 5. Deployment & Execution Guide

To bring JUMBO online, you must initialize both the Brain and the HUD simultaneously.

**Step 1: Start the HUD (Frontend)**
Open a terminal, navigate to the `frontend` folder, and launch the Next.js development server.
```bash
cd frontend
npm run dev
```

**Step 2: Start the Brain (Backend)**
Open a second terminal, activate the Python virtual environment, and launch the LiveKit watcher.
```bash
venv\Scripts\activate
python agent.py dev
```

**Step 3: Connect**
Navigate to `http://localhost:3000` in Google Chrome or Microsoft Edge. Grant microphone permissions, and JUMBO will establish the secure WebRTC uplink. You can immediately begin speaking to him!

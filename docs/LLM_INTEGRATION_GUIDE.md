# LLM Integration Guide — Throng4

Throng4 can optionally connect to an LLM agent for hypothesis discovery and cross-game principle extraction. This guide explains how to set up your own integration.

---

## Architecture Overview

Throng4 uses a **file-based + CLI handshake** pattern — no persistent API connection required:

```
Training Loop → generates brief (JSON) → you paste into LLM
LLM responds → JSON array of ops → ingest script applies them
```

There are two integration modes:

| Mode | Description | Files |
|---|---|---|
| **Offline (recommended)** | Generate a brief, paste into any LLM chat, paste response back | `generate_crossgame_brief.py`, `ingest_crossgame_inbox.py` |
| **Real-time (OpenClaw)** | Live messaging via OpenClaw gateway during training | `throng4/llm_policy/openclaw_bridge.py` |

---

## Option 1: Offline File-Based (Any LLM)

This works with **any LLM** — ChatGPT, Claude, Gemini, local models, etc. No API keys needed.

### Step-by-step

1. **Generate a brief** with current training data:
   ```bash
   python generate_crossgame_brief.py
   ```
   This creates `experiments/crossgame_brief.json`.

2. **Copy the system prompt** from `experiments/CROSSGAME_PROMPT.md` (for cross-game) or `experiments/TETRA_PROMPT.md` (for per-game Tetris/Atari analysis).

3. **Paste into your LLM:**
   - System message: contents of the prompt file
   - User message: contents of `experiments/crossgame_brief.json`

4. **Save the LLM's JSON response** to `experiments/crossgame_inbox.json`.

5. **Ingest the response:**
   ```bash
   python ingest_crossgame_inbox.py
   ```

### Automating as a cron job

You can automate steps 1, 3-5 with any LLM API. Example pseudocode:

```python
import json, subprocess

# 1. Generate brief
subprocess.run(["python", "generate_crossgame_brief.py"])

# 2. Load prompt and brief
with open("experiments/CROSSGAME_PROMPT.md") as f:
    system_prompt = f.read()
with open("experiments/crossgame_brief.json") as f:
    brief = f.read()

# 3. Call your LLM API (replace with your provider)
response = your_llm_api.chat(
    system=system_prompt,
    user=brief,
    temperature=0.7
)

# 4. Save response
with open("experiments/crossgame_inbox.json", "w") as f:
    f.write(response)

# 5. Ingest
subprocess.run(["python", "ingest_crossgame_inbox.py"])
```

For overnight automation, wrap this in a cron job or Windows Task Scheduler task.

---

## Option 2: Real-time via OpenClaw

[OpenClaw](https://github.com/nicepkg/openclaw) provides a gateway server that bridges your local training loop to an LLM agent in real time.

### Setup

1. **Install OpenClaw** following their docs.

2. **Configure your agent** in `~/.openclaw/openclaw.json`:
   ```json
   {
     "gateway": {
       "port": 3000,
       "auth": { "token": "YOUR_TOKEN_HERE" }
     },
     "agents": {
       "defaults": {
         "workspace": "~/.openclaw/workspace"
       }
     }
   }
   ```

3. **Start the gateway:**
   ```bash
   openclaw gateway start
   openclaw gateway health   # verify it's running
   ```

4. **Run training with bridge enabled:**
   ```bash
   python train_tetris_curriculum.py --tetra
   ```

The `OpenClawBridge` class in `throng4/llm_policy/openclaw_bridge.py` handles all communication. It:
- Sends observations via `openclaw agent --agent main --message "..."`
- Buffers messages offline when the gateway is down
- Writes daily memory logs to the workspace

### Custom LLM Backend

If you don't use OpenClaw, you can implement your own bridge by subclassing or replacing `OpenClawBridge._send_to_agent()`. The method takes a string message and returns a `TetraResponse` with the LLM's reply.

---

## Protocol Reference

### Hypothesis Operations (inbox format)

| Op | Action | Required Fields |
|---|---|---|
| `ADD` | Add new hypothesis | `name`, `description`, `game`, `llm_score`, `llm_priority`, `llm_notes` |
| `RETIRE` | Retire an existing hypothesis | `name`, `llm_notes` |
| `MUTATE` | Create variant of existing | `parent`, `name`, `description`, `llm_score`, `llm_priority`, `llm_notes` |
| `PRINCIPLE` | Cross-game principle | `id`, `text`, `env_class`, `params`, `evidence`, `confidence` |

### Blind Protocol

The `OfflineGenerator` in `throng4/llm_policy/offline_generator.py` supports a **blind mode** where game identity is hidden from the LLM. Games are labeled `Environment-A`, `Environment-B`, etc. This prevents the LLM from using prior knowledge about specific games, forcing it to reason from abstract features only.

See `experiments/TETRA_PROMPT.md` § "Blind Generalization Mode" for the full blind protocol spec.

---

## Files Reference

| File | Purpose |
|---|---|
| `experiments/TETRA_PROMPT.md` | System prompt for per-game hypothesis analysis |
| `experiments/CROSSGAME_PROMPT.md` | System prompt for cross-game principle extraction |
| `generate_crossgame_brief.py` | Generates training data brief for LLM |
| `ingest_crossgame_inbox.py` | Ingests LLM's JSON response into hypothesis store |
| `throng4/llm_policy/openclaw_bridge.py` | Real-time bridge to OpenClaw gateway |
| `throng4/llm_policy/offline_generator.py` | Offline file-based hypothesis generation |
| `throng4/meta_policy/tetra_client.py` | High-level client wrapping the bridge |
| `throng4/meta_policy/principle_store.py` | Persistent cross-game principle storage |

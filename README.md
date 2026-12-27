# Vibecoding Build (6 GB GPU)

# 1. HARDWARE

| Component | Specification |
| :--- | :--- |
| Processor | 11th Gen Intel(R) Core(TM) i7-11800H @ 2.30GHz (2.30 GHz) |
| Installed RAM | 16.0 GB (15.7 GB usable) |
| Graphics card | NVIDIA GeForce RTX 3060 Laptop GPU (6 GB)<br>Intel(R) UHD Graphics (128 MB) |
| Storage | 434 GB of 954 GB used |
| System type | 64-bit operating system, x64-based processor |

# 2. MODEL

| Category | Parameter | Type/Value | Rationale |
| :--- | :--- | :--- | :--- |
| Model | Build/Format | unsloth/Qwen3.5-9B-GGUF<br>(No mmproj) | Best all-rounder in terms of:<br>Translating plain English into intent (#1)<br>Writing code according to a structured prompt (#1)<br>Fresh-chat consistency and minimizing drift when adding features / fixing bugs (#2)<br>When compared to Qwen2.5-Coder-7B-Instruct (Q4_K_M)#1 for Criterion 3, Qwen3.5-4B (Q4_K_M), unsloth/gemma-4-E4B-it-qat (UD-Q4_K_XL), unsloth/gemma-4-12B-it-qat (UD-Q4_K_XL)#1 for Criterion 1 but too big and slow, prism-ml/bonsai-27b (Q1_0).<br>Removing the mmproj vision projector saves ~0.92 GB of VRAM for text/code generation. |
| | Quantization | IQ4_XS | Best 4-bit fit for 6 GB VRAM. Keeps strong 4-bit syntax accuracy while shaving ~0.51 GB off Q4_K_M so that almost all model layers (weights) fit on the GPU. |
| | Size | ~5.17 GB | Leaves tight but workable room for KV cache and compute buffers on a 6 GB VRAM. |
| Load Parameters | Engine Override | CUDA 12 llama.cpp (Windows) | Default. Allows Qwen3.5’s hybrid attention architecture to run at full speed. |
| | Context Length | 24576 | Raised from 12288-16384 to accommodate Structured Prompt + thinking trace + full.html without midway truncation. |
| | GPU Offload | 32 (Max) | Offload as many layers to the faster GPU as possible (vs keeping them in the slower CPU). Step up layer by layer until just below the 5.5 GB Dedicated GPU Memory with 0 GB Shared GPU Memory (Windows shared VRAM thrashing is far slower than cleanly keeping 2–4 layers on the CPU). |
| | Max Concurrent Predictions | 1 | Saves VRAM for GPU layers and context. Parallel requests multiply KV cache and memory overhead. |
| | Offload KV Cache to GPU Memory | ON | Qwen3.5-9B uses only 8 full-attention layers, so a 16K Q8_0 KV cache takes only ~0.25–0.3 GB. Keeping it on the GPU prevents major prompt-processing slowdowns. |
| | Flash Attention | ON | Reduces VRAM overhead and speeds up long-context prompt processing (e.g. when pasting existing HTML code for addition of features / fixes). |
| | K Cache Quantization Type | Q8_0 | Saves VRAM while keeping code rewrites accurate. Avoid Q4_0 for coding as it degrades exact #id matching and brace tracking across long HTML files. |
| | V Cache Quantization Type | Q8_0 | ^ |
| Inference Parameters | Enable Thinking | ON | Essential for the 9B model to obey the CONTRACT header’s negative constraints, and catch missing #ids, unclosed tags, etc. before emitting code. |
| | Reasoning Budget | 2048 | Gives the model enough room to audit #ids and Math/Physics logic while hard-stopping runaway think loops from eating into the context limit. |
| | Temperature | 0.6 | Official Qwen3.5 Thinking mode temperature setting for precise coding tasks. Avoid 0.1-0.2 as it increases the risk of reasoning loops (only use if Thinking OFF). |
| | Limit Response Length | OFF | Unnecessary since Reasoning Budget has already been set. |
| | Context Overflow | Truncate Middle | Avoid Rolling Window as it silently drops earlier conversation history from the context. |
| | Top K Sampling | 20 | Official Qwen 3.5 default. Trims low-probability tokens that cause HTML/CSS/JS syntax typos without choking reasoning diversity. |
| | Repeat Penalty | 1 (Disabled) | Official Qwen 3.5 default. Values above 1.0 penalize repeated HTML tags, CSS variables and matching #id strings between HTML and JS, breaking the code. |
| | Presence Penalty | 0 (Disabled) | Official Qwen 3.5 setting for precise coding in Thinking mode. Prevents synonym drift on #ids and variable names. Raise to 0.3-0.5 only if thinking loops. |
| | Top P Sampling | 0.95 (Default) | Official Qwen 3.5 Thinking mode default. Keeps multi-step reasoning chains fluent and coherent. |
| | Min P Sampling | 0 (Disabled) | Official Qwen 3.5 default. Avoids double-filtering, as Top K = 20 and Top P = 0.95 already constrain the token tail cleanly. |

# 3. INFERENCE ENGINE

**LM Studio**	– From https://lmstudio.ai/download | Windows installer (x86)
* Developer Mode OFF
* Start Local LLM Service on Login OFF

## Under Model Server > Local Server > Server Settings:
* Server Port: 1234 (Default)
* Serve on Local Network: OFF (Restricts my LM Studio server to local programs on my PC – like Open WebUI, keeping it completely invisible to other devices on the same Wi-Fi network so that strangers can't hijack my GPU.)
* Allow per-request MCPs: OFF
* Allow calling servers from mcp.json: OFF
(Ensures no client or script talking to LM Studio's local server can trigger MCP tool integrations.)
* Enable CORS: OFF (Blocks random websites from secretly sending requests to http://127.0.0.1:1234 in the background.)
* Just-in-Time Model Loading: ON (So that Open WebUI's model dropdown can automatically load whichever model is selected without having to manual swap them in LM Studio first.)
* Only Keep Last JIT Loaded Model: ON (Unloads previous model so that at most 1 model is loaded via JIT at any given time and multiple models don’t compete for the 6 GB VRAM.)

# 4. ORCHESTRATION LAYER

## Open WebUI
1. Install uv (Python Package Runner):
```powershell
powershell -ExecutionPolicy ByPass -c "irm [https://astral.sh/uv/install.ps1](https://astral.sh/uv/install.ps1) | iex"
```
2. Close and reopen PowerShell so that the uvx command will be recognized in subsequent steps.
3. Create the data folder for Open WebUI:
```powershell
mkdir C:\open-webui\data -Force
```
4. Install Open WebUI with uv tool (Python 3.12):
```powershell
uv tool install --python 3.12 open-webui
```
5. Prevent non-local web pages from making requests to Open WebUI’s backend:
```powershell
setx CORS_ALLOW_ORIGIN "http://localhost:8080;[http://127.0.0.1:8080](http://127.0.0.1:8080)"
```
6. Close and reopen PowerShell so that the new CORS_ALLOW_ORIGIN setting will be recognized in subsequent steps.
7. Launch Open WebUI:
```powershell
$env:DATA_DIR="C:\open-webui\data"
open-webui serve
```
8. In the browser, open http://localhost:8080 to access Open WebUI and create a local admin account.
9. In LM Studio, under Model Server > Local Server, start the server.
10. Under Settings:
* Preferences > Previews > Check that iframe Sandbox Allow Same Origin: OFF (So that any AI-generated code stays trapped in its own sandbox, and cannot access my Open WebUI account and browser data.)
*Only toggle ON temporarily if a specific preview requires it and you trust completely the code, then turn it back OFF.
* System Model > Chats:
  * Title Generation: OFF (If ON, summarizes the chat into a short title for the left sidebar.)
  * Follow Up Generation: OFF (If ON, writes clickable suggested follow-up questions at the bottom of the response.)
  * Tags Generation: OFF (If ON, auto-creates category tags for the chat.)
(Toggling OFF all of these settings prevents Open WebUI from making extra hidden requests to the AI model after every reply, which speeds up chats and avoids overloading the GPU.)
* Connections > + > OpenAI-Compatible (Chat Completions) > Set API Base URL to http://localhost:1234/v1, API Key to lm-studio and Provider (under Advanced) to LM Studio (so that Open WebUI can manage and switch LM Studio’s models cleanly) > Verify connection > Save
* Models > Toggle ON qwen3.5-9b > Check that:
  * Advanced Params > Function Calling: Default
  * Tools: None
  * Builtin Tools > Ask User: OFF | Notes: OFF | Tool Creation: OFF
  * Legacy > Code Execution > Enable Code Interpreter: OFF (Ensures that the AI model only replies with text, or code if asked, without automatically executing Python scripts on its own.)

*To update Open WebUI, ensure that it isn’t running, then enter this PowerShell command:
```powershell
uv tool upgrade open-webui
```

# 5. STRUCTURED PROMPT

## For creating the MVP:
_*Keep to 1 primary visual + max 3 controls + 2 readouts!_
```
Create a single self-contained .html file (HTML, CSS, and vanilla JavaScript only, no external libraries) simulating [CONCEPT_NAME] on a [WIDTH]x[HEIGHT] <canvas>.

# Layout & Styling:
* Center the simulation in a clean, [dark/light] card layout with the canvas on top (or left) and a control panel below (or right).
* Keep the UI compact so everything fits on one screen without scrolling.

# Visuals & Simulation Rules:
* Objects to draw: [WHAT_APPEARS_ON_CANVAS]
* Animation loop: Update the simulation each frame using requestAnimationFrame with time step [TIME_STEP_APPROACH]. / Update [ELEMENT] dynamically according to [VARIABLE].
* Math & Physics formulas:
  * [FORMULA_1]
  * [FORMULA_2]
* Boundary & Edge rules: [HOW_OBJECTS_BEHAVE_AT_EDGES_OR_LIMITS]
* Mouse interaction (optional): [CLICK_OR_DRAG_BEHAVIOR]

# Controls & Live Readouts:
* Slider 1: [VARIABLE_1] from [MIN] to [MAX], step [STEP], default [DEFAULT] (controls [WHAT_IT_CHANGES]).
* Slider 2: [VARIABLE_2] from [MIN] to [MAX], step [STEP], default [DEFAULT] (controls [WHAT_IT_CHANGES]).
* Toggle / Button 1: [MODE_OR_ACTION] (e.g., Pause/Resume or switch modes).
* Reset Button: Restores all sliders, object positions, and simulation variables to their initial defaults.
* Live Readout Panel: Display real-time values for [OUTPUT_METRIC_1] and [OUTPUT_METRIC_2] rounded to [DECIMAL_PLACES] decimal places.

# IMPORTANT:
* Include a `<!-- === CONTRACT: DO NOT RENAME OR REMOVE === -->` comment right below `<!DOCTYPE html>` listing all key element IDs, state variables and core functions, before continuing with the remaining code.
* Output a single fenced code block.
```

_*The CONTRACT header is important for preserving consistency and minimizing drift in key element IDs, state variables and core functions during code rewrites (e.g. when re-prompting in a fresh chat to add features or fix bugs). It is also more effective and context-saving than a system prompt overloaded with rules and negative constraints._

## Examples of what to fill in for each placeholder:

| Placeholder | What to Fill In | Examples |
| :--- | :--- | :--- |
| [CONCEPT_NAME] | The specific STEM phenomenon | Snell's Law Laser Refraction, 2D Projectile Motion, Pendulum Energy Conservation |
| [WIDTH]x[HEIGHT] | Internal pixel resolution of the canvas | 600x400 for standard shapes/graphs; 350x350 or 400x400 if calculating every pixel (heatmaps/waves) |
| [WHAT_APPEARS_ON_CANVAS] | Shapes, colors, trails, or grids | A blue circle (ball) leaving a dotted trajectory trail, a ground line, and a vector arrow showing velocity |
| [TIME_STEP_APPROACH] | How time advances per frame | Fixed small step dt = 0.02 (best for stable physics) or incrementing frame counter t += 0.05 |
| [FORMULA_1 / 2] | Exact JS-ready math expressions | vx = v0 * Math.cos(angleRad), y = y + vy * dt, theta2 = Math.asin((n1 / n2) * Math.sin(theta1)) |
| [BOUNDARY_RULES] | Prevents crashes, NaNs, or runaway values | Bounce off walls by inverting velocity (vx = -vx), clamp values between min and max, or stop when y >= groundY |
| [CLICK_OR_DRAG_BEHAVIOR] | Direct canvas manipulation | Click and drag the draggable circle handle to move the wave source, or None (controls via sliders only) |
| [STEP] | How finely a slider moves | 1 for whole numbers (angles, counts), 0.01 or 0.1 for rates/indices |

## Useful coding/Javascript terms to drop into the prompt:
* **requestAnimationFrame**: The standard browser loop that updates animations smoothly at ~60 frames per second. Always ask for this instead of setInterval.
* **ctx.createImageData / putImageData**: Fast pixel-by-pixel drawing. Include this whenever your sandbox colours every pixel (e.g. wave interference, heat diffusion, electric field grids).
* **ctx.arc / ctx.beginPath / ctx.stroke**: Standard 2D canvas drawing commands for circles, lines and curves. Mentioning "draw a fading trail using an array of the last 50 (x, y) points" works very reliably.
* **Euler integration (dt = 0.02)**: Updating position and velocity in tiny steps (x += vx * dt). Tell the model to run 4–5 sub-steps per frame if fast-moving objects tunnel through walls.
* **Clamp (Math.max(min, Math.min(max, val)))**: Forces a number to stay inside safe bounds. Crucial for preventing NaN errors (e.g. Math.asin() receiving a number slightly above 1.0 during total internal reflection).
* **State object (const state = { ... })**: Asking the model to store all simulation variables in a single state object makes the Reset button reliable because one function can cleanly reset every value.
* **Event listeners (mousedown, mousemove, mouseup)**: The three mouse events needed if you want draggable handles on a <canvas>. Tell the model to also cancel dragging on mouseleave so handles don't stick to the cursor.

## Samples that the structured prompt is based on:

Gas Laws Piston Chamber
```
Create a single self-contained .html file (HTML, CSS, and vanilla JavaScript only, no external libraries) simulating an ideal gas in a piston chamber on a 600x400 <canvas>.
# Visuals & Physics:
* Draw a sealed rectangular chamber on the canvas with a movable right-side piston wall.
* Spawn 60 small circular gas particles inside the chamber with random positions and random velocity angles.
* Update particle positions each frame using requestAnimationFrame. Bounce particles elastically off the 4 chamber walls (do NOT calculate particle-to-particle collisions). Clamp positions inside the walls if the piston moves inward so particles never escape.
* Scale each particle's speed proportionally to \(\sqrt{T}\) where \(T\) is Temperature.
# Controls & Readout:
* Slider 1: Volume (\(V\)) from 20% to 100% (moves the right piston wall horizontally).
* Slider 2: Temperature (\(T\)) from 100 K to 600 K (adjusts particle speed and shifts particle color from blue at 100 K to red at 600 K).
* Button: Reset to default values (\(V = 70\%\), \(T = 300\text{ K}\)).
* Live numeric readout panel showing Volume, Temperature, and Calculated Pressure using \(P = (N \cdot T) / V\) (with \(N = 60\)), plus a simple horizontal pressure bar gauge.
```

Predator–Prey (Lotka–Volterra) Population Sandbox
```
Create a single self-contained .html file (HTML, CSS, and vanilla JavaScript only, no external libraries) simulating a Lotka–Volterra predator-prey ecosystem on a 700x400 <canvas>.
# Math & Simulation:
* Track Rabbit population (\(x\), starts at 40) and Fox population (\(y\), starts at 9).
* Advance the simulation using small Euler steps (dt = 0.02, running 5 steps per animation frame) with the equations:
  * dx = (alpha * x - beta * x * y) * dt
  * dy = (delta * x * y - gamma * y) * dt
* Keep delta = 0.02 and gamma = 0.5 fixed. Clamp populations so they never go below 0.1.
* Store the last 500 time points and draw two live scrolling line curves on the canvas: green for Rabbits, orange/red for Foxes, with labeled Y-axis gridlines and a legend.
# Controls & Readout:
* Slider 1: Rabbit Birth Rate (\(\alpha\)) from 0.2 to 1.5 (default 0.8).
* Slider 2: Fox Predation Rate (\(\beta\)) from 0.01 to 0.10 (default 0.04).
* Buttons: Pause / Resume and Reset (clears history and resets populations and sliders to defaults).
* Live numeric badges showing current Rabbits and Foxes counts rounded to whole numbers.
[NOTE: If the Euler integration in the Predator–Prey chart drifts upward over long runs, a single follow-up asking it to switch to RK4 (Runge–Kutta 4) usually stabilizes the loops cleanly.
```
Wave Interference Ripple Tank
```
Create a single self-contained .html file (HTML, CSS, and vanilla JavaScript only, no external libraries) simulating a 2D wave interference ripple tank on a 400x400 <canvas> (scaled via CSS to 500x500 for smooth 60fps performance).
# Visuals & Math:
* Maintain an array of draggable wave sources, starting with 2 sources at (150, 200) and (250, 200).
* Each frame using requestAnimationFrame, increment time t and compute pixel colors directly using ctx.createImageData / putImageData:
  * For each pixel (x, y), sum Math.sin(k * dist - omega * t) across all active sources, where dist is the Euclidean distance from (x, y) to the source.
  * Normalize the summed amplitude by the number of sources so values stay between -1 and 1.
  * Color positive values bright cyan/white (crests), 0 deep navy/black (destructive nodes), and negative values dark blue (troughs).
* Draw small draggable white circles with dark borders on top of the canvas at each source's (x, y) position so the user can click and drag them smoothly with the mouse.
# Controls & Readout:
* Slider 1: Frequency from 0.5 to 3.0 (controls wave speed/oscillation rate omega).
* Slider 2: Wavelength from 15 to 60 pixels (sets wavenumber k = (2 * Math.PI) / wavelength).
* Toggle / Radio or Button: Switch between 2 Sources and 3 Sources (adds a third draggable source at (200, 120)).
* Button: Reset to restore default source positions, frequency, and wavelength.
* Live readout showing the Distance in pixels between Source 1 and Source 2.
[NOTE:
* 400x400 internal resolution: Computing Math.sin() and Math.sqrt() for 160,000 pixels per frame runs smoothly in vanilla JS without needing WebGL shaders (which small local models often misconfigure).
* Explicit ImageData instruction: Prevents the model from trying to draw thousands of fillRect(x, y, 1, 1) calls per frame, which would freeze the browser.]
```

# 6. FIX PROMPTS
Open WebUI > Workspace > Prompts > + Create Prompt:

## FIND AND REPLACE PATCH (/patch)
```
Fix the bug below using minimal, exact find-and-replace patches ONLY. Do NOT rewrite the whole file, and do NOT rename any existing #id attributes, data fields, or safeStorage methods.

Issue / Error: [Paste console error OR describe unwanted behaviour]
Expected behaviour: [Describe ONE specific feature, tweak or bug fix in plain English. Optional: Specify any new element ID, default value or edge case.]

Output ONLY these two items and stop:
1. A 1-sentence root-cause diagnosis.
2. One or more patch blocks formatted strictly as below (FIND: must match my code verbatim, including indentation):
FIND:
[exact 3–6 lines from my code]
REPLACE WITH:
[exact corrected lines]

Relevant code:
[Paste the full `.html` file here]
```
_*Where possible, use targeted FIND AND REPLACE PATCHES + manual edits to the existing code whenever fixing bugs or adding small features._
## FULL REWRITE (/rewrite)
```
# REQUESTED FIX:
[Describe ONE specific feature, tweak or bug fix in plain English. Optional: Specify any new element ID, default value or edge case.]

# IMPORTANT
* Do NOT rename, remove, or reorganize existing HTML element IDs, CSS layout/styling, state keys, or core function names unless the requested change explicitly requires it.
* Preserve all existing behaviors, defaults, reset logic, and event listeners unrelated to the requested fix.
* Keep the UI compact and responsive within the existing layout structure.
* Output ONLY the complete fixed `.html` file in a single fenced code block.

# EXISTING HTML:
[Paste the full `.html` file here]
```
_*Each time a 4B-12B quantized model regenerates a complete .html file from scratch, it has to re-emit thousands of tokens, multiplying the probability of dropping an event listener, forgetting a CSS rule or silently stubbing a function. So, only use FULL REWRITES for missing/new features that span many sections (e.g. HTML layout + CSS + JS state + event wiring)._

# 7. WORKFLOW FOR GENERATION OF HTML INTERACTIVES

1. Launch Open WebUI:
```powershell
$env:DATA_DIR="C:\open-webui\data"
open-webui serve
```
2. In the browser, open http://localhost:8080 to access Open WebUI and log into the local admin account.
3. In LM Studio, under Model Server > Local Server, start the server.
4. Stage 1: Generate the complete minimum viable product (MVP) in a single pass.
   * Fill in the Structured Prompt. Keep to 1 primary visual + max 3 controls + 2 readouts.
   * Start a new chat, select “qwen3.5-9b” and check that Web Search is OFF.
   * Paste in the Structured Prompt and hit Enter.
   * Verify that the HTML interactive works and check for the core features.
   * If the output is too far-off from your intent, or there are too many missing features or errors, refine the Structured Prompt for clarity and prune over-ambitious features. Then, paste it in a fresh chat to regenerate the HTML interactive.
5. Stage 2: Add features or implement fixes.
   * Start a fresh chat each time with “qwen3.5-9b” selected and Web Search OFF.
   * Below the fix prompt, paste in the full `.html` file for the model’s reference.
   * Where possible, use targeted FIND AND REPLACE PATCHES (/patch) + manual edits to the existing code (e.g. in the original chat used to generate the MVP).
   * Only use FULL REWRITES (/rewrite) for missing/new features that span many sections (e.g. HTML layout + CSS + JS state + event wiring).
   * You can reveal the Thinking trace to read the model’s reasoning and better understand the fixes being made.
6. Once satisfied, save or download the interactive in the Artifact preview pane.

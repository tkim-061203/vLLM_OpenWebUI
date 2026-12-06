# Open WebUI Verilog Tools - User Guide

Complete guide for using Open WebUI with vLLM and custom Verilog development tools on a local server. The project ships five Open WebUI functions (one Pipe + four Actions) that let an LLM lint, simulate, visualize, and analyze Verilog directly in the chat using local EDA tools (Verilator, Icarus Verilog, Yosys).

## Prerequisites

### EDA Tools

The functions shell out to local EDA executables. Install the ones you need:

| Tool | Used by | Install (Ubuntu/Debian) |
| :--- | :--- | :--- |
| **Verilator** | Syntax Checker, Auto-Fix Pipe | `sudo apt install verilator` |
| **Icarus Verilog** (`iverilog`, `vvp`) | Testbench Generator & Simulator | `sudo apt install iverilog` |
| **Yosys** | Schematic Viewer, Logic Gate Report | `sudo apt install yosys` |
| **Graphviz** (`dot`) | Schematic Viewer (Yosys `show`) | `sudo apt install graphviz` |

All tools must be on your `PATH`, or point each function's valve to the explicit executable path.

### Runtime

- **vLLM** serving an OpenAI-compatible endpoint (used by the Pipe and the Testbench Action for code generation).
- **Open WebUI** for the chat interface and function hosting.
- Python deps used inside the functions (`requests`, `httpx`, `pydantic`) ship with Open WebUI.

## 1. Activate Conda Environment

```bash
conda activate openwebui
```

## 2. Start vLLM Server

Host the DeepSeek-Coder-6.7B model:

```bash
vllm serve deepseek-ai/deepseek-coder-6.7b-instruct \
    --max-model-len 32768 \
    --port 8000
```

**Key Parameters:**

- `--max-model-len 32768`: Context window size (matches the Pipe's default `context_length`).
- `--port 8000`: API endpoint at `http://localhost:8000`.

The functions call the OpenAI-compatible endpoint at `http://localhost:8000/v1`. Update each function's valve if you change host/port.

## 3. Start Open WebUI

**Command:**

```bash
open-webui serve
```

Access at: **[http://localhost:8080](http://localhost:8080)**

**Default Admin Credentials:**

- Email: `admin1@example.com`
- Password: `123456789`

## Project Structure

```text
vLLM_OpenWebUI/
├── src/
│   ├── openwebui_verilator_pipe.py     # Verilog Syntax Auto-Fix (Pipe)
│   ├── openwebui_verilator_action.py   # Verilog Syntax Checker (Action)
│   ├── openwebui_testbench_action.py   # Testbench Generator & Simulator (Action)
│   ├── openwebui_schematic_action.py   # Schematic Viewer / Yosys (Action)
│   └── openwebui_logicgates_action.py  # Report Logic Gates / Yosys (Action)
├── temp/                  # Working dir: generated .v, .ys, .dot, .svg, sim outputs
├── res/                   # Screenshots / diagrams
├── README.md              # This file
└── README_FutureWork.md   # Planned features (COMBA-PROMPT & REFINE-Verilog)
```

## Admin Panel Configuration

### Uploading Custom Functions

To use the custom Verilog tools, upload them through Open WebUI's admin panel:

1. **Access Admin Panel**
   - Navigate to **Settings** → **Admin Panel** → **Functions**

2. **Add New Function**
   - Click the **"+"** button to create a new function
   - Copy the content from one of the Python files in `src/`
   - Paste it into the function editor

3. **Enable the Function**
   - Toggle the function to **enabled** state
   - Configure any custom settings in the "Valves" section (paths, timeouts, model, etc.)
   - Click **Save**

4. **Verify Installation**
   - Start a new chat with your model
   - For Actions: action buttons (e.g., "Check Verilog Syntax") appear below messages once the assistant produces Verilog code
   - For the Pipe: it runs automatically as a model in the chat

### Common Valves

All five functions default `temp_dir` to **`/home/nntkim/vLLM_OpenWebUI/temp`**. The directory is created automatically on load (`os.makedirs(..., exist_ok=True)`).

**Note:** Update `temp_dir` and every tool path (`verilator_path`, `iverilog_path`, `vvp_path`, `yosys_path`) to match your system if they are not on `PATH`.

## Custom Tools

This project includes five custom Open WebUI functions (one Pipe + four Actions) for Verilog development.

### 1. Verilog Syntax Auto-Fix (Pipe)

**File:** `src/openwebui_verilator_pipe.py` · version 1.1.0

A "Pipe" function that wraps the model. It calls the LLM, extracts any Verilog code from the response, lints it with Verilator, and — if syntax errors are found — automatically loops back to the LLM to regenerate corrected code until it passes or the retry limit is hit.

**Features:**
- **Automatic & Proactive**: Runs as a pipe model; no button clicks required.
- **Self-Healing**: Builds a fix prompt from the Verilator errors and re-queries the LLM in a retry loop.
- **Testbench Filtering**: Skips modules whose names start with `tb_` or `test_`.
- **Verified Output**: Appends a ✅ status when all modules pass Verilator verification.
- **Configurable Retries**: `max_retries` (default `3`).
- **Context Management**: Estimates tokens (~4 chars/token), computes dynamic `max_tokens`, can truncate history, and surfaces a "conversation too long" message on context overflow.

**Valves:**
- `verilator_path` (default `verilator`)
- `temp_dir` (default `/home/nntkim/vLLM_OpenWebUI/temp`)
- `llm_api_url` (default `http://localhost:8000/v1/chat/completions`)
- `model_name` (default `deepseek-ai/deepseek-coder-6.7b-instruct`)
- `max_retries` (default `3`)
- `enable_auto_fix` (default `true`) — when off, the response is returned untouched
- `context_length` (default `32768`)
- `min_response_tokens` (default `2048`)

**Usage**: Enable in the Admin Panel and select it as the model in chat. It intercepts and verifies Verilog code blocks automatically.

---

### 2. Verilog Syntax Checker (Action)

**File:** `src/openwebui_verilator_action.py` · version 1.0.0

Manual action button that validates Verilog syntax using Verilator's lint-only mode (`verilator --lint-only`).

**Features:**
- Extracts Verilog code blocks from the last assistant message.
- **Testbench Skipping**: Ignores modules starting with `tb_` or `test_`.
- Checks syntax for every detected hardware module.
- Color-coded results: 🟢 Syntax OK, 🟡 Passed with warnings, 🔴 Syntax errors.
- Filters out verbose Verilator informational output (Verilation Report lines).

**Valves:** `verilator_path`, `temp_dir`.

**Usage:** Click the **"Check Verilog Syntax"** action button below a message containing Verilog code.

---

### 3. Testbench Generator & Simulator (Action)

**File:** `src/openwebui_testbench_action.py` · version 1.0.0

Generates a testbench with the LLM, then compiles and runs it with Icarus Verilog.

**Features:**
- Extracts the first Verilog module from the last assistant message.
- Asks the LLM (via the OpenAI-compatible endpoint, `temperature=0.1`) to generate a `tb_<module>` testbench that drives inputs, prints `TEST PASSED`/`TEST FAILED`, and ends with `$finish`.
- Compiles with `iverilog` and simulates with `vvp`.
- Classifies the run as ✅ passed / ❌ failed / ⚠️ completed by scanning stdout, and shows both the generated testbench and the simulation log in chat.

**Valves:**
- `iverilog_path` (default `iverilog`), `vvp_path` (default `vvp`)
- `temp_dir`, `timeout` (default `120`s)
- `openai_api_base` (default `http://localhost:8000/v1`)
- `model_name` (default `deepseek-ai/deepseek-coder-6.7b-instruct`)

**Usage:** Click the **"Generate & Run Testbench"** action button after receiving Verilog design code.

---

### 4. Schematic Viewer (Action)

**File:** `src/openwebui_schematic_action.py` · version 2.0.0

Generates a gate-level schematic from Verilog using Yosys.

**Features:**
- **Smart Filtering**: Picks the first non-testbench module (skips `tb_`/`test_`) from the last assistant message.
- Runs a Yosys script (`read_verilog → hierarchy -check -top → proc → opt → show -format svg`) — Graphviz produces the SVG.
- Reads the generated SVG, embeds it inline as a base64 data URI, and reports cell/wire/module counts parsed from Yosys output.

**Valves:**
- `yosys_path` (default `yosys`)
- `temp_dir`, `timeout` (default `60`s)
- `use_netlistsvg` (default `false`) — reserved flag for optional netlistsvg-based rendering

**Usage:** Click the **"Schematic Viewer (Yosys)"** action button to visualize the module structure.

---

### 5. Report Logic Gates (Action)

**File:** `src/openwebui_logicgates_action.py` · version 1.0.0

Reports the logic gates and cells used after Yosys synthesis.

**Features:**
- Selects the first non-testbench module and saves it as `<module>_gate_report.v`.
- Runs a Yosys script (`read_verilog → hierarchy -check -top → synth → stat`).
- Parses the `stat` output into a **Summary** table (wires, ports, bits, total cells) plus a **Cell Breakdown** table of logic gates (AND, OR, NOT, …), tolerating both Yosys output formats.

**Valves:** `yosys_path`, `temp_dir`, `timeout` (default `60`s).

**Usage:** Click the **"Report Logic Gates (Yosys)"** action button to see a hardware resource breakdown.

## Resources

### Open WebUI Functions Documentation

For detailed information on creating and using custom functions in Open WebUI:

**[Open WebUI Functions Guide](https://docs.openwebui.com/features/plugin/functions/)**

This documentation covers:

- Function structure and syntax (Pipes vs. Actions)
- How to upload and manage functions
- Event hooks (`__event_emitter__`) and integration patterns
- Best practices for custom tool development

### Safe Code Execution for Open WebUI

**Reference:** [Safe Code Execution by EtiennePerot](https://github.com/EtiennePerot/safe-code-execution)

This project's Verilog tools are inspired by the safe code execution pattern used in Open WebUI, which lets LLMs execute code securely through sandboxed environments.

## Notes

- Ensure the vLLM server is running before using the Pipe or Testbench Action — both call the OpenAI-compatible endpoint.
- The model is exposed at the OpenAI-compatible endpoint (`/v1`).
- Custom functions must be uploaded through Open WebUI's admin panel.
- Generated artifacts (`.v`, `.ys`, `.dot`, `.svg`, `*_sim.vvp`) are written to `temp_dir`.

## Future Development

For planned features based on research papers (COMBA-PROMPT & REFINE-Verilog), see:

**[README_FutureWork.md](README_FutureWork.md)**

![Pipe function flow](res/flow%20pipe_fuction.png)

# KeFlow IDE for Windows
Turn plain-text `.kef` workflows or single prompts into reviewable code changes—using local models (Ollama / LM Studio) or cloud APIs.  
[![Download v1.1.2 for Windows](https://img.shields.io/badge/Download-v1.1.2_for_Windows-2ea043?style=for-the-badge)](https://github.com/ken2521t/keflow-ide/releases/latest) [![Terms](https://img.shields.io/badge/Terms-Proprietary_Freeware-1f6feb?style=for-the-badge)](TERMS.md)

![KeFlow IDE building and verifying a .kef workflow](assets/keflow-workflow-demo.gif)

---

## Download

Download either Windows x64 edition from [Latest Release (v1.1.2)](https://github.com/ken2521t/keflow-ide/releases/latest).

| Edition | File | Notes |
| :--- | :--- | :--- |
| **Installer** | `KeFlow-IDE-1.1.2-Windows-x64.exe` | Interactive setup with Start menu entry and optional **KeFlow IDE** desktop shortcut. |
| **Portable** | `KeFlow-IDE-1.1.2-Windows-x64-Portable.exe` | Runs directly with no installation. Prompts on first launch to add a **KeFlow IDE Portable** desktop shortcut; settings and history stay in your Windows profile. Keep the EXE in a persistent folder. |

### Verify Checksum & Windows SmartScreen

Because the public builds are currently **unsigned**, Windows Defender SmartScreen may display *"Windows protected your PC"* on first launch.

1. Verify the executable SHA-256 checksum in PowerShell against the matching `.sha256` file from the release:
   ```powershell
   Get-FileHash -Algorithm SHA256 ".\KeFlow-IDE-1.1.2-Windows-x64-Portable.exe"
   ```
   - `KeFlow-IDE-1.1.2-Windows-x64.exe`: `8624ec3e8e9d83840d015fb131a3c53855c73028a635b4c537874b7641f8c3bc`
   - `KeFlow-IDE-1.1.2-Windows-x64-Portable.exe`: `6a75588afda0599cbfa21c7da309e67105ace6afa1b1f2f84ea7b9292a04adce`
2. Once the hash matches, select **More info → Run anyway** on the SmartScreen prompt.

### Updates

From version `1.1.2`, KeFlow checks its [official update feed](https://raw.githubusercontent.com/ken2521t/keflow-updates/main/latest.json) on first launch and while the app is open. When a newer release is available, select **Get update** to download the matching Windows edition, then close KeFlow IDE before running the new installer or replacing the portable EXE. You can manually check or disable auto-checks under **Settings > Updates** (older builds can paste the official feed URL there once).

---

## Quick Start

### 1. Choose Your Workspace Mode

KeFlow IDE offers two workspace layouts (switchable anytime under **Settings > General**):

- **Agent Focus** — A calm prompt canvas that drafts `.kef` workflows and transitions straight into live preview and task verification.
- **Full IDE** — File explorer, syntax-highlighted code editor, inline/split diff review, terminal, MCP servers, and KeFlow orchestration sidebar.

<p align="center">
  <img src="assets/agent-focus.png" alt="KeFlow IDE Agent Focus mode with live workspace preview" width="49%" />
  <img src="assets/keflow-diff-review.png" alt="KeFlow IDE Full IDE showing reviewable inline diff" width="49%" />
</p>

### 2. Connect a Local or Cloud Model

1. Select **Open Folder** to grant access to a project directory.
2. Open **Settings > Providers & Keys** and choose a cloud provider (Gemini, Vertex AI, Anthropic Claude, NVIDIA NIM, OpenAI, or a custom endpoint) or **Local (Ollama / LM Studio)**.
3. For **LM Studio**, start its local server, enter `http://127.0.0.1:1234/v1`, click **Fetch Live Models**, and choose your installed model.

### 3. Write & Run a `.kef` Workflow

1. Create a UTF-8 file named `workflow.kef` in your project folder (in Windows Notepad, choose **All files** when saving so it keeps the `.kef` extension), or download [examples/workflow.kef](https://raw.githubusercontent.com/ken2521t/keflow-ide/main/examples/workflow.kef).
2. In KeFlow IDE, open your project folder, switch to **KeFlow Tasks**, review the file targets and `?CHECK:` criteria, and select **Run All**.

```text
@PROJECT: Welcome page
!RULE: Keep the page self-contained and usable offline.
#TASK: Create the welcome page
$FILE: index.html
<SPEC: Write a single HTML page with the heading "Welcome" and a short introduction.
?CHECK: Opening index.html shows the heading and introduction.
```

Start each task with `#TASK:`, list project-relative targets under `$FILE:`, describe the work under `<SPEC:`, and add at least one observable assertion under `?CHECK:`.

To share a workflow in your own repository, review its instructions and paths for private data first, then upload the `.kef` file.

---

## Security

KeFlow IDE is distributed as a ready-to-use desktop application; its source code and build tools are maintained privately by the developer (see [TERMS.md](TERMS.md)). Third-party license notices are bundled with the app (`third-party-licenses.txt`).

- **Encrypted Credential Vault:** Provider API keys and MCP credentials are encrypted on Windows via Windows-protected storage (`safeStorage`). Each built-in and custom provider uses an isolated vault slot, and generic `sk-...` keys trigger a **Prefix Safeguard** so keys are never broadcast across multiple endpoints.
- **Strict Workspace Jail & Autonomy Tiers:** Open **Settings > Security & Permissions** to choose from 5 autonomy tiers (`Read-Only`, `Strict`, `Workspace Safe`, `Dev Balanced`, `Full Autonomous`), **AI Auto Review** risk checks, **Strict Workspace Jail** (blocks `../` traversal and paths outside your open folder), and **Embedded Browser** domain scope controls.
- **Local-Only Option & Secret Hygiene:** Choose a local Ollama or LM Studio endpoint to keep model requests on your machine. Portable JSON backups explicitly strip all API keys and tokens. Update checks contact GitHub, and external MCP services only receive the arguments passed to their tools.

<p align="center">
  <img src="assets/security-key-vault.png" alt="Shared sk- prefix safeguard and isolated provider vault" width="49%" />
  <img src="assets/security-workspace-jail.png" alt="Strict Workspace Jail, AI Auto Review, and Browser security scope" width="49%" />
</p>

---

## MCP Extensions & Skills

- **MCP Servers:** Open a project folder, then open **MCP Servers** in the Full IDE. Add a trusted `stdio` command, Streamable HTTP URL, or legacy SSE URL, or import server JSON. Select **Connect & list tools**, provide JSON arguments, and choose **Run tool**. Local servers run under your Windows account permissions. For the built-in GitHub read-only preset, set `Authorization=Bearer <your-token>` in its editor. Disable access in **Settings > Security & Permissions** to close active connections.
- **Skills & Rules:** Open **Skills & Rules** to create personal skills (can be set to run automatically) or project skills saved in `.keflow-skills.json`. Type `/` at the start of a message or `@` while typing to pick a skill or workspace file.
- **Conversation Outline & Bookmarks:** Hover or focus a line in the conversation outline to preview turns, jump to a question, or bookmark turns and sessions under **Saved**.

---

## Terms & Examples

- **Application:** Free to use under [TERMS.md](TERMS.md) (all rights reserved; source code remains private).
- **Workflow Examples:** Files under [`examples/`](examples/) are licensed under the MIT License ([`examples/LICENSE`](examples/LICENSE)).

# KeFlow IDE for Windows

KeFlow IDE helps you turn a task into a reviewable set of file changes. Use chat for individual requests, or describe a sequence of tasks in a plain-text `.kef` workflow.

Download the installer or portable executable from [Windows releases](https://github.com/ken2521t/keflow-ide/releases/latest). Each executable has a matching SHA-256 checksum.

KeFlow IDE is distributed as a ready-to-use desktop application. The developer maintains the KeFlow source and build tools privately. Third-party license notices are included with the application.

Double-click the Windows x64 file ending in **-Portable.exe** to open KeFlow IDE. It unpacks into a temporary folder and opens the app under your Windows account. Settings and chat history stay in your Windows profile between launches. You can verify the download with its matching SHA-256 file using PowerShell's Get-FileHash command.

On first launch, choose **Yes** to add **KeFlow IDE Portable** to your desktop. Choose **No** to open the app and remember your choice. Keep the portable EXE in a folder you plan to keep. If you move or replace it with a differently named release, open the new EXE once to update the shortcut.

The installer offers its own **KeFlow IDE** desktop shortcut during interactive setup. You can also open the installed app from the Start menu.

Choose **Open Folder** to grant access to a project. Under **Settings > Providers & Keys**, select a provider or choose **Local (Ollama / LM Studio)**. For LM Studio, start its local server and enter http://127.0.0.1:1234/v1. Sync the model list and choose your installed chat model.

From version 1.1.2, KeFlow checks its [official update feed](https://raw.githubusercontent.com/ken2521t/keflow-updates/main/latest.json) on first launch and while the app is open. When a newer version is available, select **Get update** to download the matching Windows edition in your browser. Close KeFlow IDE before running the installer or replacing the portable executable. Under **Settings > Updates**, you can run a manual check or turn off automatic checks. Users of older builds can enter the official feed URL there once.

## Write and share a workflow

1. Create an empty project folder. Inside it, create a UTF-8 text file named `workflow.kef`. In Windows Notepad, choose **All files** when saving so the file keeps its `.kef` extension.
2. Copy the example below or download the [example file](https://raw.githubusercontent.com/ken2521t/keflow-ide/main/examples/workflow.kef). To download it from GitHub, open the file and choose **Download raw file**.
3. In KeFlow IDE, choose **Open Folder** and select your project folder. Open the KeFlow panel, select the plan and review its file targets and checks. Configure your model before choosing **Run All**.
4. To share the plan in your own repository, choose **Add file > Upload files** on GitHub, select the `.kef` file and commit it. Review its instructions and paths for private information before sharing.

```text
@PROJECT: Welcome page
!RULE: Keep the page self-contained and usable offline.
#TASK: Create the welcome page
$FILE: index.html
<SPEC: Write a single HTML page with the heading "Welcome" and a short introduction.
?CHECK: Opening index.html shows the heading and introduction.
```

Start each task with `#TASK:`. List project-relative targets under `$FILE:`, describe the work under `<SPEC:`, and add at least one observable result under `?CHECK:`. Add another task block to extend the plan.

## Security and data

The Windows desktop app encrypts provider settings and MCP credentials using Windows-protected storage. Chats and ordinary preferences are saved in the Windows profile. A request to a model can include your message, conversation context, selected project content, attachments, and applicable skill instructions. Choose a local model endpoint if you want model requests to stay on your machine. Update checks contact GitHub. External MCP services receive the arguments supplied to their tools.

Use **Settings > Security & Permissions** to review capabilities before executing a workflow. The public downloads are unsigned. To verify a download, compare the output of `Get-FileHash -Algorithm SHA256 "path-to-file.exe"` with its matching checksum from the same release.

## MCP extensions

Open a project folder, then open MCP Servers in the full IDE. Add a trusted stdio command, Streamable HTTP URL or legacy SSE URL, or import the server JSON. Choose **Connect & list tools**, select a tool, enter its JSON arguments, then choose **Run tool**. Local servers run with your account permissions and may require Node.js, Python or the executable specified by the extension. Set request headers in the server editor or its JSON. The GitHub preset uses the official hosted read-only endpoint. In its editor, enter Authorization=Bearer followed by a space and your GitHub token. Disable access in Settings > Security & Permissions to close active connections.

## Skills and conversations

Open **Skills & Rules** to create a personal skill or, with a folder open, a project skill. Project skills are stored in `.keflow-skills.json` in that folder. Type `/` at the beginning of a message or `@` while writing to choose a skill. Enter selects it so you can add instructions before sending. The @ menu also includes workspace files. Personal skills can be set to run automatically.

Hover or focus a line in the conversation outline to preview a question and its answer. Select the line to jump to the question, or use the bookmark in the preview to save that turn. In chat history, bookmark a conversation and use **Saved** to find it again.

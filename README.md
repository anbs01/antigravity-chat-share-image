# Chat to Image for Antigravity

<p align="center">
  <img src="assets/logo.svg" width="128" height="128" alt="Chat to Image Logo" />
</p>

<p align="center">
  <strong>Export Antigravity AI conversations into elegant, high-resolution long image cards.</strong><br>
  Selective Turn Checkbox · 750px Retina Styling · 4000px Smart Multi-Card Slicing · 100% Offline & Zero Token Cost
</p>

<p align="center">
  <b>English</b> · <a href="./README.zh-CN.md">简体中文</a>
</p>

## 📸 Preview

| Dark Theme | Light Theme |
| :---: | :---: |
| <img src="assets/preview-dark.png" width="380" alt="Dark Theme Card Preview" /> | <img src="assets/preview-light.png" width="380" alt="Light Theme Card Preview" /> |

<details>
<summary>Sidecar panel screenshot</summary>
<p align="center">
  <img src="assets/preview-panel.png" width="420" alt="Sidecar Control Panel" />
</p>
</details>

---

## 🌟 Overview & Key Motivation

After extensive coding and debugging sessions with AI assistants, sharing lengthy technical discussions, architecture decisions, or diagnostic reports is a common challenge:
- ❌ **Raw Text Copying**: Strips Markdown hierarchy, syntax highlighting, and table formatting.
- ❌ **Traditional Scrolling Screenshots**: Tedious and prone to aggressive compression (downsampling) by instant messaging apps (e.g. WeChat, Slack, Discord), resulting in unreadable blur.
- ❌ **Public URL Sharing**: Poses accidental intellectual property and proprietary code leakage risks.

**Chat to Image** runs directly inside Antigravity's native auxiliary sidecar panel. It allows developers to freely pick conversation turns, automatically formats them with syntax highlighting, and renders them into professional 750px Retina long cards. With one click, images are copied directly to your clipboard or exported to your Downloads folder.

---

## 🚀 Key Highlights

### 1. 100% Offline & Zero Token Consumption
- **Pure Local Data Access**: Directly accesses local SQLite databases and session transcripts in read-only mode. No LLM APIs are invoked, incurring zero token expense.
- **Client-Side Rendering**: Powered by bundled offline Markdown and Canvas rasterization engines. Zero telemetry and zero cloud dependencies.

### 2. 4,000px Safe Slicing · Smart Multi-Card Pagination
- **Downsampling Defense**: Mobile image decoders often blur images exceeding 4096px. We introduce a 4,000px safe height threshold.
- **Smart Semantic Pagination**: When conversations exceed 4,000px, content is never truncated. Instead, it is automatically paginated into consecutive cards (`Card #1 / 2`, `Card #2 / 2`) with contextual continuation tags.

### 3. Adaptive Dark / Light Dual Themes
- **🌙 Dark Cyber Theme**: Premium obsidian slate background (`#18191c`), luminous text (`#f1f5f9`), and code styling tailored for dark IDE environments.
- **☀️ Classic Light Theme**: Crisp pure white background (`#ffffff`) with high-contrast typography (`#1f2329`).
- **Synchronized UI Theming**: Changing the theme dropdown switches both the long card output and the sidecar control interface in real time.

### 4. 750px Retina Layout & JetBrains Mono Highlighting
- Dedicated 750px off-screen sandbox ensures optimal mobile and desktop reading dimensions.
- High-fidelity monospaced code blocks with syntax highlighting, clean table grids, and blockquote accents.

### 5. Dual-Channel Export: Clipboard & Physical Downloads
- **📋 Copy to Clipboard**: Browser Clipboard API out of the box, plus direct Win32 clipboard injection via PowerShell WinForms on Windows to bypass Webview focus restrictions.
- **💾 Save / Download All PNGs**: Directly writes PNG files to your `Downloads` directory across platforms (and automatically highlights the files in Windows Explorer).

---

## 📦 Installation

### One-Line Install (Recommended)
Run the official Antigravity CLI command to automatically download, install, and enable the plugin (Windows / macOS / Linux):
```bash
agy plugin install https://github.com/anbs01/antigravity-chat-share-image
```

<details>
<summary>No <code>agy</code> CLI? Expand manual installation (Git / ZIP)</summary>

#### Option A: Git Clone
- **Windows (PowerShell)**:
  ```powershell
  git clone https://github.com/anbs01/antigravity-chat-share-image.git "$env:USERPROFILE\.gemini\config\plugins\chat-share-image"
  ```
- **macOS / Linux**:
  ```bash
  git clone https://github.com/anbs01/antigravity-chat-share-image.git ~/.gemini/config/plugins/chat-share-image
  ```

#### Option B: Offline ZIP Install
1. Download the archive from [GitHub Releases](https://github.com/anbs01/antigravity-chat-share-image/releases).
2. Extract it, rename the folder to `chat-share-image`, and place it in your plugins directory (make sure `plugin.json` sits directly inside it):
   - **Windows**: `%USERPROFILE%\.gemini\config\plugins\chat-share-image`
   - **macOS / Linux**: `~/.gemini/config/plugins/chat-share-image`
3. Reload or restart Antigravity.

</details>

---

## 📖 Quick Start

1. **Launch Extension**:
   Open Antigravity, click **Extensions** in the right-hand panel, and select **Chat to Image**.
2. **Select Conversation**:
   The dropdown list automatically sorts your active sessions by latest activity.
3. **Select Turns & Generate**:
   - By default, all turns are unchecked. Use **Select All**, **Clear**, or **Last 3 Turns** for rapid selection.
   - Click **⚡ Generate Image Cards** to preview the rendered cards.
4. **Share**:
   - Click **📋 Copy Card** and paste (`Ctrl + V`) directly into your messaging app;
   - Or click **📦 Download All PNGs** to batch-save all cards to your local `Downloads` folder.

---

## 📄 License

MIT License. Designed with precision for Antigravity AI Agent users.

<p align="center"><img src="images/euklid-editor.svg" width="96" height="96" alt="Euklid Editor logo"></p>

<h1 align="center">Euklid Editor</h1>

<p align="center">A lightweight, native text and code editor for Windows with a built-in <b>Preview</b> and <b>Terminal</b>.<br>
A modern take on the classic Notepad++ workflow, without Electron. Free for everyone.</p>

<p align="center"><a href="https://apps.microsoft.com/detail/9NGXBT327D13"><b>Get it from the Microsoft Store</b></a> · <a href="https://github.com/Duclevn/EuklidEditor/releases/latest"><b>Download from GitHub</b></a> · <a href="https://github.com/Duclevn/EuklidEditor/issues">Report an issue</a></p>

![A Markdown file in Reading view with Claude Code running in the Terminal column on the right](screenshots/1-preview-terminal-default.png)

## Why Euklid Editor

- **Light and native.** No Electron. The editor alone uses about 17 MiB of memory; Preview and Terminal start only when you open them.
- **Editor, Preview and Terminal in one window.** Write, read the result and run commands side by side.
- **A home for your AI coding agent.** Run Claude Code, Codex or another agent beside your files. Euklid Editor has no AI of its own.
- **Private.** No telemetry, no account. Your files and settings stay on your computer.

## What's new in 1.1.1

- Replace and Replace All stay in place when the match count appears. Maximizing the Terminal keeps Replace All limited to your selection.
- Tab close buttons appear without moving nearby tabs. Switching between menus on Windows is smoother.
- Explorer follows the active file across split editors. Collapse or expand the workspace folder below the Explorer heading.
- Return from a maximized Terminal to the same place in a Markdown document, PDF, image or CSV table.

[See all changes in 1.1.1](release-notes/v1.1.1.md) · [Read mode and the new window layout in 1.1.0](release-notes/v1.1.0.md) · [Terminal and agent shortcuts in 1.0.5](release-notes/v1.0.5.md)

## Download

- **[Microsoft Store](https://apps.microsoft.com/detail/9NGXBT327D13) (recommended)** installs updates automatically.
- **Installer** — Run `EuklidEditor-<version>-windows-x64-setup.exe` from [GitHub Releases](https://github.com/Duclevn/EuklidEditor/releases/latest) to install or update.
- **Portable** — Extract `EuklidEditor-<version>-windows-x64.zip` into a new folder and run `EuklidEditor.exe`.

You need **Windows 11** or **Windows 10 version 1809 or later** on an x64 PC. The Terminal and some previews, including diagrams and math, require the Microsoft Edge WebView2 Runtime.

Windows SmartScreen may warn you because the GitHub downloads are unsigned. Check the file's SHA-256 against the release notes or use the Microsoft Store.

## Features

- **Editor** — Edit code with syntax highlighting, use multiple cursors or split the editor to see two files.
- **Preview and Reading view** — Read Markdown, diagrams, PDFs and tables in a tab or beside the text. Export Markdown as PDF.
- **Terminal and agents** — Open several shells in tabs, run your agent and review proposed Claude Code edits.
- **Workspace and Find** — Browse a folder, jump to a file by name and review replacements across files before you confirm.
- **Tools** — Compare files side by side or encode and decode text with Base64 or URL encoding.

## Screenshots

| | |
|---|---|
| ![The editor's right-click menu offers Add Selection to Claude Code while Claude Code runs in the Terminal](screenshots/10-add-to-agent-default.png) | ![Find highlights two matches in the Markdown text beside a preview of the table](screenshots/3-editor-tools-default.png) |
| ![OpenAPI Preview lists the Orbit Sync API endpoints](screenshots/5-openapi-default.png) | ![PlantUML sequence diagram showing how a note syncs across devices](screenshots/7-plantuml-default.png) |
| ![KaTeX formulas for retry delays in Markdown](screenshots/8-katex-default.png) | ![Reader Mode shows a Markdown page with a flowchart and a status table](screenshots/2-view-only-default.png) |
| ![A quarterly PDF report with charts in Reader Mode](screenshots/6-pdf-default.png) | ![Compare Files highlights differences between two C++ files side by side](screenshots/9-compare-default.png) |

## Keyboard shortcuts

| Action | Shortcut |
|---|---|
| Command Palette | `Ctrl+Shift+P` |
| Go to File | `Ctrl+P` |
| Find | `Ctrl+F` |
| Find in Files | `Ctrl+Shift+F` |
| Switch between Read and Edit | `Ctrl+Alt+R` |
| Preview to the Side | `Ctrl+Shift+V` |
| Show or hide the Terminal | `` Ctrl+` `` |
| Maximize or restore the Terminal | `Ctrl+Shift+M` |
| Add to Agent in Terminal | `Ctrl+Alt+K` |
| Next problem in Terminal output | `F8` |

Press `F1` for the full [User Guide](USER-GUIDE.md), or choose **Help → User Guide**.

## Open with

The Store version and installer add Euklid Editor to **Open with** for text, Markdown, source code, scripts, configuration files and formats such as CSV, JSON and HTML.
To make it the default for a file type, right-click a file in Windows File Explorer and choose **Open with → Choose another app → Euklid Editor → Always**.

## Privacy

Euklid Editor collects no telemetry and previews files offline. Programs you run in the Terminal can use the network. See the [privacy statement](PRIVACY.md).

## Source code and license

Euklid Editor is free software under the [GNU General Public License, version 3 or later](LICENSE) (GPL-3.0-or-later).
For the full source, download `EuklidEditor-<version>-source.zip` attached to each [release](https://github.com/Duclevn/EuklidEditor/releases). Since 1.0, this archive also includes Scintilla and Lexilla. GitHub's automatic source downloads contain only the public documentation.

The name and logo are covered separately. See [TRADEMARKS.md](TRADEMARKS.md).

Copyright (C) 2026 Duclevn.

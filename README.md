<p align="center"><img src="images/euklid-editor.svg" width="96" height="96" alt="Euklid Editor logo"></p>

<h1 align="center">Euklid Editor</h1>

<p align="center">A lightweight, native text and code editor for Windows with a built-in <b>Preview</b> and <b>Terminal</b>.<br>
A modern take on the classic Notepad++ workflow, without Electron. Free for everyone.</p>

<p align="center"><a href="https://apps.microsoft.com/detail/9NGXBT327D13"><b>Get it from the Microsoft Store</b></a> · <a href="https://github.com/Duclevn/EuklidEditor/releases/latest"><b>Download from GitHub</b></a> · <a href="https://github.com/Duclevn/EuklidEditor/issues">Report an issue</a></p>

![Euklid Editor with a Markdown Preview and the integrated Terminal running Claude Code](screenshots/1-preview-terminal-default.png)

**Why Euklid Editor**

- **Light and fast.** A native Windows program, no Electron. The editor alone uses about 17 MiB of memory in a 1600×1000-pixel window (a maximised window on a 4K display needs more, because Windows keeps a picture of every pixel); Preview and Terminal cost nothing until you open them.
- **Editor, Preview and Terminal in one window.** Live Preview of Markdown (with Mermaid, PlantUML and math), PDF, images, CSV and OpenAPI, and Export as PDF, beside your text.
- **A good home for the AI coding agent you already use.** A real Terminal with tabs, a full-height column or maximize, one-click Claude Code, Codex, opencode, Copilot CLI, Gemini CLI and Pi, and a link that shows Claude Code's changes in a review window. Euklid Editor has no AI of its own: your agent, your account.
- **Private, safe and familiar.** No telemetry, accounts or network requests of its own; hot exit and safe saves; VS Code and Sublime Text keys; free and open source (GPL-3.0).

New here? Open **Help → Documentation** (`F1`): the first two sections take five minutes.

## Download

- **Microsoft Store (recommended):** [apps.microsoft.com/detail/9NGXBT327D13](https://apps.microsoft.com/detail/9NGXBT327D13). The Store version is signed by Microsoft and updates itself.
- **Installer:** from [Releases](https://github.com/Duclevn/EuklidEditor/releases/latest), run `EuklidEditor-<version>-windows-x64-setup.exe`. It installs for your user only, needs no administrator rights and updates an older install in place.
- **Portable:** unzip `EuklidEditor-<version>-windows-x64.zip` anywhere and run `EuklidEditor.exe`. The portable copy registers nothing on your system.

Requirements: Windows 10 (1809 or later) or Windows 11, x64. Preview and Terminal use the Microsoft Edge **WebView2 Runtime**, which comes preinstalled on Windows 11.

**"Windows protected your PC"?** The GitHub downloads are not code-signed, so Microsoft Defender SmartScreen does not recognise the publisher and asks you to confirm. Check the SHA-256 checksum listed in the release notes, then choose **More info → Run anyway**. The Microsoft Store version installs without this warning.

## Features

- **Editor:** fast Scintilla editing, syntax highlighting, brace matching, highlight of the selected word, word wrap, zoom, multi-cursor and a split editor. Saves keep your encoding and line endings (UTF-8/16/32 with BOM detection), never write half a file, and notice when another program changed the file.
- **Hot exit:** closing Euklid Editor keeps unsaved edits and open tabs for the next start. You can turn it off in Settings.
- **Preview:** Markdown (tables, code highlighting, Mermaid, PlantUML, KaTeX math), YAML, OpenAPI/Swagger, CSV, PDF and images. Everything renders offline, with network access blocked. JSON and XML files have no Preview (an OpenAPI document in JSON does). PDF, images, CSV and Markdown without diagrams or math are drawn by Euklid Editor itself, so they open without the browser engine and use much less memory.
- **Reading view:** a Markdown file, PDF, image, CSV table, diagram or HTML page opens rendered in its own tab, next to the Terminal, with no third column of text. **Edit** in the title bar (`Ctrl+Alt+R`) shows the text, **Read** renders it again; each tab keeps its own view. New files open as text, and **Preview to the Side** (`Ctrl+Shift+V`) still shows the text and its Preview side by side.
- **Reader Mode** (`Ctrl+Alt+V`): the whole window shows just the file, as its Preview or as read-only text, with nothing else around it. New windows always open in the editing window.
- **Terminal:** integrated PowerShell, Command Prompt, Git Bash and WSL in up to ten tabs, below the editor or in a full-height column on the right, maximized with `Ctrl+Shift+M`, a local link that lets Claude Code started in it open files and show its changes in a review window (Accept or Reject), with your own profiles in a JSON file, copy and paste as in Windows Terminal, `Ctrl+click` on file paths and links in the output, Find, full key events for programs that ask for them, a dot and a taskbar flash when a background tab rings the bell, progress on the tab and the taskbar button, a question before a multi-line paste into a shell that cannot tell pasted text from typing, and dropped files typed as paths. An optional setting marks each PowerShell command with a bar showing whether it succeeded (`Ctrl+Up` and `Ctrl+Down` jump between commands). Euklid Editor asks before closing over a running command. While a Windows screen reader runs it turns on xterm's screen reader mode, and its cursor stops blinking when Windows animations are off.
- **Workspace:** folder Explorer with file-type icons, drag and drop, delete to the Recycle Bin, Go to File (`Ctrl+P`) with fuzzy search, and Find in Files (`Ctrl+Shift+F`) with results grouped by file, files to include and exclude, and Replace in Files (`Ctrl+Shift+H`), which confirms first and skips files changed since the search.
- **Start page and Open Recent:** with no document open, the editor shows Open File and Open Folder, your recent files and folders, and the main keys; just start typing for a new file. File → Open Recent (`Ctrl+R`) keeps the last 10 files and folders.
- **Command Palette** (`Ctrl+Shift+P`): every command, the ones you used recently first, Go to Line, Go to Symbol, color theme, language and indentation pickers. Help → Keyboard Shortcuts (`Ctrl+K Ctrl+S`) lists every key.
- **Run and edit tools:** Run Active File (`F5`), Run Selection (`F9`) and Open in Terminal (`Ctrl+Alt+T`); sort, deduplicate, trim and join lines; Format Document for JSON, XML and SVG (`Shift+Alt+F`); Title, Sentence and Invert case; bookmarks (`F2`); Find in selection (`Alt+L`); optional auto-closing brackets and quotes; in Markdown, Enter continues lists, quotes and tasks, and Edit > Markdown toggles task items, formats tables and promotes or demotes headings; Reopen with Encoding and Save with Encoding; whitespace and line-ending marks, rulers and folding. The Preview follows the editor's scroll position. **Export as PDF** (File menu, or the button in the Preview header) saves a Markdown document as A4 PDF pages in paper colors.
- **Tools menu:** **Compare Files** (two files side by side, differences tinted, `F7` / `Shift+F7` to jump between them, unsaved edits included) and Base64 and URL encode/decode of the selections (or the whole document), applied as one undo step.
- **Built-in User Guide:** Help → Documentation (`F1`) opens the full guide in its own window, offline, with a table of contents and search.
- **Find and Replace:** find as you type, match count, regular expressions, case and whole-word options.
- **Themes:** Default (Mariana-style), Dark and Light, with a compact custom title bar that keeps Windows Snap Layouts. The Terminal can follow the theme or use its own color scheme (Campbell, One Half, Solarized, Tango).

| | |
|---|---|
| ![Editing tools beside the Markdown Preview](screenshots/3-editor-tools-default.png) | ![OpenAPI Preview](screenshots/5-openapi-default.png) |
| ![PlantUML sequence diagram](screenshots/7-plantuml-default.png) | ![KaTeX math](screenshots/8-katex-default.png) |
| ![Reader Mode](screenshots/2-view-only-default.png) | ![PDF Preview in Reader Mode](screenshots/6-pdf-default.png) |
| ![Compare Files with the differences tinted](screenshots/9-compare-default.png) | |

## Open with

The installer and the Store version add Euklid Editor to File Explorer's **Open with** menu for these file types. Your default apps do not change; to always open a type in Euklid Editor, choose **Open with → Choose another app → Euklid Editor → Always**.

| Type | Extensions |
|---|---|
| Markdown | `.md` `.markdown` `.mdown` `.mkd` `.mdx` |
| Text | `.txt` `.log` |
| JSON | `.json` `.jsonc` `.json5` `.geojson` `.webmanifest` |
| YAML | `.yaml` `.yml` |
| Configuration | `.toml` `.ini` `.cfg` `.conf` `.properties` `.editorconfig` `.gitignore` `.gitattributes` `.env` |
| CSV | `.csv` `.tsv` |
| XML, HTML, SVG | `.xml` `.xsd` `.xsl` `.xslt` `.html` `.htm` `.svg` |
| Diagrams | `.mmd` `.mermaid` `.puml` `.plantuml` |
| C/C++ | `.c` `.h` `.cc` `.cpp` `.cxx` `.hh` `.hpp` `.hxx` `.inl` `.ipp` `.cu` |
| Python | `.py` `.pyw` `.pyi` |
| JavaScript, TypeScript | `.js` `.mjs` `.cjs` `.jsx` `.ts` `.tsx` `.mts` `.cts` |
| Style sheets | `.css` `.scss` `.less` |
| Scripts | `.sh` `.bash` `.zsh` `.ps1` `.psm1` `.psd1` |
| Other source code | `.cs` `.java` `.kt` `.kts` `.scala` `.groovy` `.gradle` `.go` `.rs` `.swift` `.dart` `.rb` `.php` `.lua` `.sql` |

Files opened while Euklid Editor is running, or several selected at once, open as tabs in the window that is already open. `EuklidEditor.exe --new-window <file>` opens a separate window.

## Keyboard shortcuts

| Action | Shortcut |
|---|---|
| Command Palette | `Ctrl+Shift+P` |
| User Guide (Help → Documentation) | `F1` |
| Go to File (type `name:12` to open at a line) | `Ctrl+P` |
| Open Recent | `Ctrl+R` |
| Keyboard Shortcuts | `Ctrl+K Ctrl+S` |
| Go to Line | `Ctrl+G` |
| Go to Symbol in the file (or type `@` in Go to File) | `Ctrl+Shift+O` |
| Find / Replace | `Ctrl+F` / `Ctrl+H` |
| Find in Files / Replace in Files | `Ctrl+Shift+F` / `Ctrl+Shift+H` |
| Toggle Explorer / Terminal / Preview to the Side | `Ctrl+B` / `Ctrl+Shift+T` (or ``Ctrl+` ``) / `Ctrl+Shift+V` |
| Read / Edit the tab | `Ctrl+Alt+R` |
| Split editor | `Ctrl+\` |
| Run Active File / Run Selection / Open in Terminal | `F5` / `F9` / `Ctrl+Alt+T` |
| New / close Terminal tab | ``Ctrl+Shift+` `` / `Ctrl+Shift+W` |
| Next / previous Terminal tab (while the Terminal has focus) | `Ctrl+Tab` / `Ctrl+Shift+Tab` (or `Ctrl+PgDn` / `Ctrl+PgUp`) |
| Reader Mode | `Ctrl+Alt+V` |
| Word Wrap | `Alt+Z` |
| Zoom in / out / reset | `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |
| Next / previous editor | `Ctrl+Tab` / `Ctrl+Shift+Tab` |
| Show All Editors / Reopen Closed Editor | `Ctrl+K Ctrl+P` / `Ctrl+K Ctrl+Shift+T` |
| Focus editor / Preview / Terminal / Explorer | `Ctrl+1` / `Ctrl+2` / `Ctrl+3` / `Ctrl+Shift+E` |
| Next / previous pane | `F6` / `Shift+F6` |
| Go back / forward | `Alt+Left` / `Alt+Right`, or the mouse back / forward buttons |
| Settings | `Ctrl+,` |

Opening the Terminal puts the cursor in the shell, and every menu item has an access key (`Alt`, then the underlined letters). With more tabs than fit, a list button beside the tab chevrons shows every open editor, and Reopen Closed Editor brings back the last closed file.

Editing keys follow VS Code and Sublime Text:

| Editing | Shortcut |
|---|---|
| Add next occurrence / select all occurrences | `Ctrl+D` / `Ctrl+Shift+L` |
| Add cursor above / below | `Ctrl+Alt+Up` / `Ctrl+Alt+Down` |
| Column (box) selection | `Ctrl+Shift+Alt+Arrows`, or `Alt`+drag |
| Move line up / down | `Alt+Up` / `Alt+Down` |
| Copy line up / down | `Shift+Alt+Up` / `Shift+Alt+Down` |
| Delete line | `Ctrl+Shift+K` |
| Toggle line comment | `Ctrl+/` |
| Uppercase / lowercase | `Ctrl+K Ctrl+U` / `Ctrl+K Ctrl+L` |
| Format Document (JSON, XML, SVG) | `Shift+Alt+F` |
| Toggle bookmark / next / previous | `Ctrl+F2` / `F2` / `Shift+F2` |
| Find in selection (in the Find bar) | `Alt+L` |

To change a shortcut, run **File › Keyboard Shortcuts (JSON)**. It opens `keybindings.json` in the VS Code format and lists every command with its default keys; saving the file applies your changes.

## Privacy

Euklid Editor collects no data: no telemetry, no accounts, no update check. See [PRIVACY.md](PRIVACY.md).

## Source code and license

Euklid Editor is free software under the GNU General Public License, version 3 or later ([LICENSE](LICENSE)). The complete source code of every version is attached to its release as `EuklidEditor-<version>-source.zip`; since 1.0 that archive also holds the Scintilla and Lexilla sources the editor is built with (older releases carry the QScintilla source next to it). The *Source code* links that GitHub adds to each release contain only the files of this page.

The name **Euklid Editor** and its logo are not covered by the license: see [TRADEMARKS.md](TRADEMARKS.md). If you publish a modified version, please give it a different name and icon.

Copyright (C) 2026 Duclevn.

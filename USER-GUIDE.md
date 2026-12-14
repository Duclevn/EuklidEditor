# Euklid Editor User Guide

Euklid Editor is a lightweight text and code editor for Windows with a **Preview**, a **Terminal** and a folder **Explorer** built in. This guide works offline and opens any time with **Help → Documentation** or `F1`.

New here? Read the next two sections (about five minutes), then use the rest as a reference.

## Why Euklid Editor

### 1. Light and fast

- A native Windows program, not a web app in disguise: no Electron, no bundled browser. It opens in a moment.
- **You pay only for what you open.** The editor alone uses about 17 MiB of memory in a 1600×1000 window (measured on the 0.9.0 release; a maximized window on a 4K screen needs more). Preview and Terminal cost nothing until you open them.
- Markdown, PDF, images and CSV are drawn by Euklid Editor itself. In the same window a Markdown Preview measured about 22 MiB for the whole program, a PDF about 42 MiB (version 0.7.0). The browser component of Windows starts only for diagrams, math, API documents and the Terminal.
- The download is about 24 MB zipped.

### 2. Editor, Preview and Terminal in one window

- Write on the left, see the result on the right, run commands below or beside it. No window juggling.
- **Preview** shows Markdown (tables, task lists, highlighted code, Mermaid and PlantUML diagrams, math), PDF, images, CSV and TSV, HTML pages (their own styles, no scripts) and OpenAPI documents. It follows your edits and your scroll position.
- **Export as PDF** turns a Markdown document into a PDF file in one step.
- The **Terminal** has tabs, PowerShell, Command Prompt, Git Bash and WSL, and can sit below the editor, in a full-height column, or fill the window.

### 3. A good home for the AI coding agent you already use

- Run **Claude Code, Codex, opencode, Copilot CLI, Gemini CLI or Pi** in a real Terminal next to your files. Each one found on your computer is in the New Tab menu, one click away.
- Give the agent the whole window with `Ctrl+Shift+M`, or keep it in a full-height column on the right.
- **Claude Code is connected to the editor.** It opens its files in tabs, can read selected text on request, and shows every change it wants to make in a review window where you press **Accept** or **Reject**.
- **Add to Agent**: right-click a file in the Explorer, an editor tab or selected text, and choose **Add to Claude Code** (or Codex, or the agent you run): the reference waits at the agent's prompt for your question. `Ctrl+Alt+K` does it from the editor.
- **Insert File Reference** types `src/main.cpp:10-20` at the prompt of any agent: the file and the lines you selected.
- **Add Note to Terminal** asks for one line of text and types `src/main.cpp:41-47 — why does this loop?` at the prompt: the lines you selected (the caret's line without a selection) and your note. Nothing is sent until you press Enter. It works from the editor; the Preview cannot tell which source lines a selection covers.
- Euklid Editor has no AI of its own and never uploads your files. Your agent, your account, your choice.

### 4. Private, safe and familiar

- **Private:** no telemetry, no accounts, no update check and no network requests of its own. Preview pages cannot reach the network.
- **Safe:** closed by accident? Unsaved edits and open tabs come back (hot exit). Saves never leave half a file and keep the encoding and line endings. A file changed by another program is noticed.
- **Familiar:** the keys of VS Code and Sublime Text, a Command Palette (`Ctrl+Shift+P`), multiple cursors, find in files, and your own keys in `keybindings.json`.
- **Free and open source** under the GPL-3.0.

## Quick guide: 10 things in 10 minutes

Ten steps for a first session. The keys are the defaults; the buttons are on screen.

1. **Open a folder.** `Ctrl+K Ctrl+O`, or **Open Folder…** on the start page. The Explorer shows it on the left (`Ctrl+B` hides and shows it). Drag files onto the window to open them.
2. **Find anything fast.** `Ctrl+P` goes to a file by a few letters of its name. `Ctrl+Shift+P` is the Command Palette: every command, with its key.
3. **Open the Terminal.** `` Ctrl+` ``, or the **Terminal** button on the activity rail (the narrow strip at the left edge). It starts in your folder. The **+** in its header opens another tab (`` Ctrl+Shift+` ``).
4. **Give it room.** In the Terminal header, **Move Terminal to the Right** puts it in a full-height column; **Maximize** (`Ctrl+Shift+M`) lets it fill the window. The same key brings the editor back.
5. **Start an AI agent.** Click the arrow beside **+** in the Terminal header and pick Claude Code (or Codex, opencode and the others on your computer). The agent is a separate program that you install and sign in to yourself; it uses your own account. In Claude Code, type `/ide`: it lists **Euklid Editor**.
6. **Ask it for a Markdown file.** For example:

   > Create notes.md with a short summary, a table comparing three options and a Mermaid diagram of the steps.

   Claude Code shows the new file in a **review window**: read it, then press **Accept** and the file is saved. Other agents write the file themselves; open it from the Explorer.
7. **Read it.** Open it from the Explorer: a Markdown file opens in **Reading view**, rendered in its tab, beside the Terminal. The table is a table, the diagram is a diagram. **Edit** in the title bar (`Ctrl+Alt+R`) shows the text; **Read** renders it again.
8. **Export it as PDF.** **File → Export as PDF…**, or the PDF button in the Preview header. Choose a name; the file is written beside your Markdown file by default.
9. **Search and edit at scale.** `Ctrl+Shift+F` searches the whole folder, `Ctrl+Shift+H` replaces across files (it asks first). `Ctrl+D` adds the next match as another cursor, so one typing edits them all.
10. **Compare, then relax.** **Tools → Compare Files…** shows two files side by side with the differences tinted. `Ctrl+Alt+V` switches to **Reader Mode**, a quiet window with nothing but the file.

Your work is kept when you close the window, so you can stop at any step and come back.

## Features in detail

The rest of this guide describes each part of Euklid Editor.

## Getting started

- **Open something.** `Ctrl+O` opens a file, `Ctrl+K Ctrl+O` opens a folder as your workspace, and `Ctrl+R` lists recent files and folders. You can also drag files onto the window, or use **Open with** in File Explorer (the installer and the Store version add it). Starting Euklid Editor with a folder (`EuklidEditor <folder>`), or handing a folder over that way to a running window, makes it the workspace, as **Open Folder** does; no document opens for it. Several paths open their files as tabs, and the last folder among them becomes the workspace. In Reader Mode a folder is ignored with a message. The Open, Save As and Open Folder windows start in the folder of the file you are editing, else your workspace folder, else where you last chose something.
- **Start typing.** With no document open the start page offers Open File and Open Folder, your recent items and the main keys. Typing on it starts a new file.
- **Find any command.** `Ctrl+Shift+P` opens the Command Palette: every command, the ones you used recently first. `Ctrl+P` goes to a file in the workspace, `Ctrl+G` to a line, `Ctrl+Shift+O` to a symbol in the current file.
- **Your work is safe.** Unsaved edits and open tabs are kept when you close the window and come back at the next start (hot exit; you can turn it off in Settings). Saves keep the file's encoding and line endings and never leave half a file. If another program changes a file you have open, Euklid Editor reloads it when you have no edits, or asks what to do when you do.

## The window

- **Title bar:** the menus, the command center, the **Read** / **Edit** button of the active tab (see [Reading view](#reading-view)), and the window buttons.
- **Activity rail** (left edge): the Explorer, Find in Files, the Terminal and Settings.
- **Editor:** tabs with a dot on unsaved files. `Ctrl+\` splits the editor into two groups that can show the same file or different ones; **View → Editor Layout** chooses one or two columns. `Ctrl+K Ctrl+P` lists every open file, and `Ctrl+K Ctrl+Shift+T` reopens the last closed one.
- **Preview** (in a reading tab, or beside the text with **Preview to the Side**: `Ctrl+Shift+V` or the panel button in the tab strip) and **Terminal** (below, or in a column on the right; `Ctrl+Shift+T` or `` Ctrl+` ``) open only when you ask for them. Euklid Editor stays small until you do.
- **Status bar:** the caret position (**Reading** in a reading tab), indentation, encoding, line endings and language; each one is clickable and offers to change it.
- In a narrow window the side panels step aside: the one you asked for last stays.
- `F6` and `Shift+F6` move the keyboard focus between the panes; `Ctrl+1`, `Ctrl+2` and `Ctrl+3` jump to the editor, the Preview and the Terminal.

## Explorer and Find in Files

- The **Explorer** (`Ctrl+B` to show or hide, `Ctrl+Shift+E` to focus) shows your workspace folder with file-type icons. Create, rename, move by drag and drop and delete files and folders there; deleting moves them to the Recycle Bin. A folder that is a symbolic link or junction is listed greyed out and is not opened, so a link never leads outside the workspace.
- **Go to File** (`Ctrl+P`) matches your typing fuzzily against every file of the workspace. `name:line` jumps to a line, and `@` lists the symbols of the current file.
- **Find in Files** (`Ctrl+Shift+F`) searches the workspace in the background and groups the results by file. It takes regular expressions, case and whole-word options, and **files to include** and **files to exclude** (glob patterns). Build folders such as `build`, `out`, `dist`, `bin`, `obj` and `target` are skipped unless you include them. Unsaved editors and files reopened with a specific encoding are searched as displayed. In a narrow window, Search takes the editor area temporarily. Press `Esc` to return to the editor.
- A replacement command can insert up to 16 MiB of UTF-8 text, including repeated regex captures. Replace All leaves the document unchanged if it exceeds the limit. Replace in Files skips each file that would exceed the remaining allowance and lists it in the results. Narrow the search and retry the skipped files.
- **Replace in Files** (`Ctrl+Shift+H`) shows, on every result, the match struck through and what it becomes. Hover a result or a file and click the `x` (or press `Delete`) to leave it out. `AB` next to the Replace field turns on Preserve Case: `MERGE` becomes `COMBINE`, `Merge` becomes `Combine`; when a case-insensitive search finds words that differ only in case, a note offers it. It asks before it changes anything and skips files that changed since the search. Files that are not open are saved at once and that cannot be undone; each open file changes in its editor, stays unsaved and can be undone with `Ctrl+Z`.

## Editing

- **Multiple cursors:** `Ctrl+D` adds the next occurrence of the selected word, `Ctrl+Shift+L` selects every occurrence, `Ctrl+Alt+Up` and `Ctrl+Alt+Down` add a cursor on the line above or below, `Shift+Alt+I` puts a cursor at the end of each selected line, and `Ctrl+U` removes the last one. Ordinary typing, paste, delete and the line commands work on all cursors at once.
- **Lines:** move (`Alt+Up`, `Alt+Down`), copy (`Shift+Alt+Up`, `Shift+Alt+Down`), delete (`Ctrl+Shift+K`), insert above or below, join (`Ctrl+J`), indent and outdent (`Ctrl+]`, `Ctrl+[`), comment (`Ctrl+/`), expand the selection by line (`Ctrl+L`). **Edit → Line** also sorts (ascending, descending, ignoring case, by number, by length), reverses, removes duplicate, empty and blank lines and trims whitespace.
- **Selection and case:** **Edit → Selection** has the case transforms (upper, lower, title, sentence, invert) and more selection helpers.
- **Code folding:** the chevrons in the gutter, `Ctrl+Shift+[` and `Ctrl+Shift+]`, and `Ctrl+K Ctrl+0` / `Ctrl+K Ctrl+J` for all.
- **Bookmarks:** `Ctrl+F2` toggles one, `F2` and `Shift+F2` go to the next and previous.
- **Format Document** (`Shift+Alt+F`) re-indents JSON, XML and SVG. It only changes whitespace, and a document with an error is left as it is, with the error in the status bar.
- **Markdown:** `Enter` continues lists, quotes and tasks; **Edit → Markdown** has Toggle Task Item, Format Table and heading promote and demote.
- **Encodings and line endings:** the status bar reopens or saves a file as another encoding (UTF-8, UTF-16, UTF-32 and Windows code pages) and converts line endings. A file that is not valid text opens as raw bytes and is saved back unchanged.
- **Run:** `F5` runs the active file and `F9` the selection in the Terminal, and `Ctrl+Alt+T` opens a Terminal in the file's folder.

## Find and Replace

`Ctrl+F` opens the Find bar over the editor, `Ctrl+H` adds Replace. It moves out of the way of the active match when space allows. It finds as you type, shows the number of matches, and offers regular expressions, match case and whole word. The regular expressions use the same syntax as Find in Files, with `$1` (or `\1`) for a captured group in the replacement.

## Preview

The Preview shows the active file rendered: in its tab ([Reading view](#reading-view)), or next to the text with **Preview to the Side**, where it follows your edits. It works offline, and its pages cannot reach the network, not even for images.

| File | Preview |
|---|---|
| Markdown | Tables, task lists, highlighted code, Mermaid and PlantUML diagrams and KaTeX math |
| YAML and JSON that is an OpenAPI document | The API reference |
| CSV and TSV | A table |
| HTML | The page with its own styles; scripts are never run |
| PDF | The pages, with zoom and search |
| PNG, JPEG, GIF, BMP, WebP, TIFF | The picture, with zoom |

An HTML page shows its own styles (CSS) but runs no scripts, and loads nothing from the network. Other JSON and XML files have no Preview. Markdown without diagrams or math, PDF, images and CSV are drawn by Euklid Editor itself, so they open quickly and use little memory; diagrams and math use the browser engine that Windows provides (the WebView2 Runtime), which starts only for those documents. With **Scroll sync** on (Settings, on by default), the Preview and the editor scroll together, and double-clicking in the Preview jumps to that line of the source. Links in a Preview open in your browser only after you confirm.

Hold `Ctrl` and turn the mouse wheel over a Markdown, CSV or diagram Preview to zoom it (50% to 300%); with the Preview focused (`Ctrl+2`), `Ctrl+=`, `Ctrl+-` and `Ctrl+0` zoom it too. The editor's own font size is not touched, and the level is remembered between sessions. PDF and pictures keep their own wheel zoom.

### Export as PDF

**File → Export as PDF…** (`file.exportPdf`, no default key; you can give it one in `keybindings.json`) and the small download button in the Preview header save the Markdown document you are editing as a PDF file.

- It is available for Markdown documents only, also in a reading tab and in Reader Mode. The text is taken as it is on screen, unsaved edits included.
- The pages are A4 with 18 mm margins, black on white whatever theme the editor uses, with page numbers in the footer. Long lines of code wrap instead of being cut. Web (`https`) links in the document stay clickable; links to a heading of the same document do not.
- You choose the name and folder; the suggestion is `<name>.pdf` beside the Markdown file. The file is written under a temporary name and renamed at the end, so a cancelled or failed export never leaves half a file or damages an existing PDF, and the Markdown file itself is never replaced.
- Pictures from the document's folder are included. Plain Markdown is exported by Euklid Editor itself; a document with diagrams or math is drawn by the browser component of Windows for the export.
- A progress window with **Cancel** appears for a long document, and the status bar tells you the file and the number of pages when it is done, with **Open** (the PDF in your default PDF viewer) and **Show in Folder** beside the message for as long as it shows.
- The limit is the same as Preview's (1 MiB of text); a larger document is refused with a message.

## Terminal

The Terminal (`` Ctrl+` `` or `Ctrl+Shift+T`, or the Terminal button on the activity rail) runs PowerShell, Command Prompt, Git Bash or a WSL distribution in the folder you choose, in up to ten tabs. `` Ctrl+Shift+` `` (or the **+** in the header) opens a new tab and `Ctrl+Shift+W` closes one; closing a tab with a running command asks first. The arrow beside **+** opens a tab with a profile you choose. Closing a tab, or stopping its shell, lets the programs in it end as in Windows Terminal: they are told the console is closing and get a moment to save; one that ignores it is ended by Windows a few seconds later. Right-click a tab for **Rename**, **Duplicate** (the same profile, started in the folder that tab is in), **Close**, **Close Others** and **Close All**; they are also in the Run menu and the Command Palette. Close Others and Close All ask once if a command is running. **Run > Open Terminal Output in Editor** (Command Palette: *Open Terminal Output in Editor*, no default key) opens the selected text of the active tab, or all of its text, as a new unsaved document, so you can search, edit, compare or save it; a very long output keeps its most recent part (about 1 MB at most) and the status bar says when something was left out.

In every Terminal tab (Command Prompt, PowerShell, Git Bash) the command `euklid` opens files as tabs in this window: `euklid notes.md`, `euklid src/main.cpp:42` or `euklid src/main.cpp:42:5` (line and column) work from any folder. `euklid` returns at once; `euklid --wait notes.md` (or `euklid-wait notes.md`) returns only when the file's tab has been closed, or the window. The tabs set `EDITOR` and `VISUAL` to `euklid-wait` and `TERM_PROGRAM` to `EuklidEditor`, so a program that asks for an editor and waits for it opens its file here as text: `git commit` without `-m`, or `Ctrl+G` in Claude Code and Codex to write a long prompt. Write, save, close the tab, and the program goes on. A value you set yourself, in the environment or in a profile's `environment` in `profiles.json`, is kept.

- Copy and paste work as in Windows Terminal, and a paste of several lines into a shell that cannot tell it from typing asks first.
- `Ctrl+click` opens a file path or a link in the output (links ask first).
- **Problems in the output.** After a build or a test run, `F8` (**Go → Next Problem in Terminal Output**) opens the next file named with a line number in the last command's output (`src/app.ts:12:5`, `main.cpp(40,2)`) at that line and selects it in the Terminal; `Shift+F8` goes back. Names of files that do not exist are skipped. Inside the Terminal, `F8` stays with the shell (PowerShell uses it to search its history): press `Ctrl+1` first, or use the Go menu.
- **Open in Preview.** When a command writes a file the Preview shows (Markdown, CSV, a picture, a PDF, a diagram) and prints its name, the Terminal offers **Open in Preview** at its bottom right; the file opens rendered in its tab. Files that were there before the command started are not offered.
- `Ctrl+F` finds in the output. A background tab that rings the bell shows a dot, and the taskbar button flashes; progress reported by a program shows on its tab.
- Files dropped onto the Terminal are typed as paths.
- **Run → Select Terminal Color Scheme…** (also in **Settings → Terminal**) gives the Terminal its own colors, independent of the color theme: Campbell, Campbell Powershell, One Half, Solarized or Tango. **Follow Color Theme** goes back to the theme's Terminal colors.
- `Shift+Enter` starts a new line in the prompt of Claude Code, Codex and similar agents; at a PowerShell prompt it keeps its own meaning.
- The Terminal sits below the editor or, with the button in its header (or **Run → Move Terminal to the Right**), in a full-height column on the right, which suits an agent such as Claude Code or a long log. Each placement remembers its own size. `Ctrl+Shift+M` (**Run → Maximize Terminal**, or the header button) makes the Terminal fill everything right of the activity rail, also from inside the Terminal; opening a file, `Ctrl+1` or the Explorer and Preview toggles bring the editor back, and a window closed while the Terminal was maximized opens maximized again.
- **Keys in the Terminal.** While a full-screen program (vim, less, htop) or an AI agent (Claude Code, Codex, opencode, Copilot CLI, Gemini CLI, Pi) runs in the selected tab, it gets the window's keys too (`Ctrl+P`, `Ctrl+B`, `Ctrl+F`, `Ctrl+Shift+F`, `F6`, `Ctrl+PgDn`, ...), as in a terminal of its own. Three keys always get you out: `` Ctrl+` `` hides the Terminal, `Ctrl+1` goes to the editor and `Ctrl+Shift+M` maximizes or restores the Terminal. At a plain shell prompt the window's keys work as everywhere else.
- **Open Folder and the Terminal.** After you open another folder, Euklid Editor asks whether the Terminal tabs waiting at a prompt should change to it (a tab running a command, or an agent, is never typed into). **Do this every time** keeps the answer; to be asked again, set `"terminalFollowWorkspace": "ask"` in `settings.json` (`"always"` or `"never"` are the kept answers).
- **Run active file or selection:** `F5` and `F9` type the command into the Terminal; **Run → Open Active File's Folder in Terminal** (`Ctrl+Alt+T`) opens a tab in the file's folder.
- **Agents:** if Claude Code, Codex, opencode, Copilot CLI, Gemini CLI or Pi is installed (found on the `PATH`), the New Tab menu lists it, and a click starts it in the workspace folder; the tab stays open as a shell when the agent exits. Euklid Editor installs no agent and runs nothing you did not install; hide one in `profiles.json` with `"hidden"` like any detected profile.
- **Run → Open Terminal Profiles (JSON)** opens `profiles.json`, where you add your own profiles (command line, arguments, start folder, environment) or hide detected ones. **Settings → Shell** has the default profile and start folder, the font, the cursor, the scrollback and a few behaviors.

### Claude Code in the Terminal

Run `claude` in a Terminal tab and Claude Code finds this window by itself (`/ide` in Claude Code shows "Euklid Editor"). From then on:

- A file Claude Code opens appears in an editor tab. Connecting, switching tabs and selecting text no longer send file references automatically. Claude Code can still ask for the list of open tabs or the currently selected text. An empty selection returns no file path.
- **A change Claude Code proposes opens in a review window** (Compare Files with **Accept** and **Reject**) instead of in the terminal. **Accept** becomes available once the comparison succeeds and the first half second has passed. It applies the change as one undo step and saves the file. You can always click **Reject**, even if the comparison fails. After the first half second, pressing `Esc` or closing the window also rejects the change. The editor refuses the proposal if the file has unsaved edits or has changed since the review opened. Check the file and ask for a fresh proposal.
- Claude Code has permission modes (cycle them with `Shift+Tab`). In its **auto mode** it writes files without asking, so no review window opens; in the default mode every change is shown here first.
- **Send Selection to Claude Code in Terminal** (Command Palette, or **Run**) sends the file and the selected lines as an @-mention. When several clients are connected, choose one by connection number and time.
- **Insert File Reference in Terminal** (Command Palette, or **Run**) types `src/main.cpp:10-20` (the file, relative to the folder, and the selected lines) at the Terminal's prompt without pressing Enter. It works with any agent or program that reads a path from its prompt, with or without the link. **Add Note to Terminal** (Command Palette, or **Run**) does the same with a note: it opens a one-line field, and **Enter** types `src/main.cpp:41-47 — your note` at the prompt (up to 500 characters, no line breaks). It has no default key; bind one in `keybindings.json` as `terminal.addNote`.
- **Add to Agent** works with Claude Code, Codex, opencode, Copilot CLI, Gemini CLI and Pi, however they were started in a Terminal tab. While one runs, the right-click menus of the Explorer (files and folders), of an editor tab and of the editor (the selection, or the file without one) offer **Add to Claude Code** (an **Add to Agent** submenu when several run; the selected Terminal tab's agent comes first), and **Run → Add to Agent in Terminal** (`Ctrl+Alt+K`, also in Reader Mode) adds the editor's selection or file to the first of them. Each agent gets its own form, relative to the folder it runs in: `@src/main.cpp#L10-20` for Claude Code, `@src/main.cpp (lines 10-20)` for opencode, Copilot CLI, Gemini CLI and Pi, the plain path for Codex. Lines with unsaved changes, or text in an unsaved document, are pasted as quoted text instead (up to 64 KB), since the file on disk does not have them. Nothing is sent until you press Enter.
- The Markdown Preview has it too: right-click a selection in it for **Add Selection to Claude Code**, which gives the source lines that selection comes from (`@notes.md#L12-18`), or right-click without a selection for **Add Shown Lines to Claude Code**, the lines on screen. The lines are found the way scroll sync finds them (headings exactly, the rest by its blocks); Markdown with diagrams or math, which the browser renders, does not offer it yet.
- **Tools → Compare with Version Before Reload** shows what any agent changed when the editor reloaded a file (see the Tools menu).
- **Changed lines.** When a file you have open and have not edited is reloaded because another program (an agent, a formatter, `git`) wrote it, a thin bar beside the text marks what changed: green for added lines, the changed color for changed lines, red on the line after lines that went. The bars move with your edits and go when you save the file.

The link works only on this computer: Euklid Editor listens on `127.0.0.1` while a Terminal shell runs, with a secret token in a file in `.claude\ide` in your user profile that only you can read, and it stops with the last shell. It adds no network traffic. To turn it off, clear **Settings → Shell → Claude Code**; it applies to Terminal tabs started afterwards. Claude Code's connection to the editor is not documented by Anthropic and may change between versions.

## Reading view

A file that has a Preview (Markdown, PDF, images, CSV and TSV, diagrams, HTML, OpenAPI) opens in **Reading view**: its tab shows the rendered document instead of the text, with a book on the tab and **Reading** in the status bar. The Explorer, the Terminal and your other tabs stay where they are, so the document reads next to the Terminal without a third column of text.

- **Edit** in the title bar, `Ctrl+Alt+R` or **View → Reading View** shows the tab's text; **Read** renders it again. Each tab keeps its own view, also when you switch tabs, save, or the file changes on disk, and after a restart.
- New files (`Ctrl+N`) and files that have no Preview open as text; their **Read** button is off.
- A place in the text shows the text: `Ctrl+F` (a PDF keeps its own Find), Go to Line, a search result, a file opened at a line (`euklid notes.md:42`, a Terminal link with a line) and a double-click in the Preview, which jumps to that line.
- **Preview to the Side** (`Ctrl+Shift+V`) shows the Preview beside the text instead, for writing with the result in view. A reading tab never shows both.
- To open files as text, clear **Settings → General → Opening files**.

## Reader Mode

Reader Mode (`Ctrl+Alt+V`, **View → Reader Mode**) turns the whole window into a quiet reader: it shows just the file, as its Preview or as read-only text, with no Explorer, tabs, Terminal or menus. Every new window starts in the editing window. Files sent to an existing window use its current mode. `Ctrl+=`, `Ctrl+-` and `Ctrl+0` zoom. Everything you were editing stays as it was, and **Edit** in the title bar brings the full window back. The editing commands, including the Tools menu, are off in Reader Mode.

## Tools menu

The **Tools** menu has six commands. None has a default key, but you can give each one in `keybindings.json`.

- **Compare Files…** (`tools.compare`) compares the text of two files line by line. The left side is the file you are editing; choose the right side from your other open files or browse for a file. The two files appear side by side in their own window with line numbers, removed, added and changed lines tinted and one shared scroll. **Next** and **Previous** (`F7` and `Shift+F7` in that window) jump between differences, **Ignore trailing whitespace** ignores spaces at the end of lines, and `Esc` or `Ctrl+W` closes the window. A file you have changed but not saved is compared as it is on screen and marked *unsaved*. If two files differ only in line endings or encoding (for example UTF-8 and UTF-8 with BOM), the window says so instead of marking every line. Files over 5 MiB, binary files and pairs that are too different to compare line by line are refused with a reason.
- **Compare with Version Before Reload** (`tools.compareBeforeReload`) shows what an outside change did: when a file changes on disk and Euklid Editor reloads it (an agent, a formatter, `git checkout`), or you use Revert File, the text from just before is kept, and this opens it beside the document as it is now. It keeps the latest reload of the three documents most recently reloaded, up to 8 MiB each, and forgets them when the document closes.
- **Base64 Encode** and **Base64 Decode** convert every selection, or the whole document when nothing is selected, as one undo step. Text is encoded as UTF-8. Decoding accepts input without `=` padding, ignores spaces and line breaks inside the data, and accepts the URL-safe alphabet (`-` and `_`).
- **URL Encode** and **URL Decode** do the same with percent-encoding (RFC 3986): letters, digits and `-` `.` `_` `~` stay, every other byte of the UTF-8 text becomes `%XX` (space is `%20`). Decoding reads `%XX` sequences only; a `+` stays a `+`, it is not turned into a space.

If any selection cannot be converted (invalid Base64, a broken `%` sequence, or a result that is not text), nothing changes at all, and the status bar says why and how many selections failed.

## Settings and keyboard shortcuts

- **Settings** (`Ctrl+,`, or the gear on the activity rail) has four pages: General (the Default, Dark and Light themes, opening files in Reading view, Preview scroll sync, hot exit), Editor (font, tab width, spaces or tabs, wrap, rulers, auto-closing brackets), Terminal (font, color scheme, cursor, scrollback) and Shell (default profile, start folder, keys, paste guard, the Claude Code link). **Reset Settings** in the Command Palette puts everything back, with an option to reset your keyboard shortcuts too.
- **Keyboard Shortcuts** (`Ctrl+K Ctrl+S`) lists every key. To change one, choose **File → Edit Keyboard Shortcuts (JSON)**: it opens `keybindings.json`, created with every command and its key as comments. Add entries in the format of VS Code:

  ```json
  { "key": "ctrl+alt+c", "command": "tools.compare" }
  ```

  A `-` before the command name removes a key (`"command": "-tools.compare"`). Comments and trailing commas are allowed, and the file is applied when you save it.
- Everything is kept for your Windows user only; nothing is uploaded.

## Keyboard shortcuts

The default keys. The command ID is what you use in `keybindings.json`.

| Action | Command ID | Default key |
|---|---|---|
| New file | `file.new` | `Ctrl+N` |
| Open file | `file.open` | `Ctrl+O` |
| Open folder | `workspace.openFolder` | `Ctrl+K, Ctrl+O` |
| Open recent | `file.openRecent` | `Ctrl+R` |
| Save | `file.save` | `Ctrl+S` |
| Save as | `file.saveAs` | `Ctrl+Shift+S` |
| Save all | `file.saveAll` | `Ctrl+Alt+S` |
| Reopen closed editor | `file.reopenClosed` | `Ctrl+K, Ctrl+Shift+T` |
| Settings | `settings.open` | `Ctrl+,` |
| Command Palette | `commandPalette.open` | `Ctrl+Shift+P` |
| Go to file | `workspace.quickOpen` | `Ctrl+P` |
| Go to line | `edit.goToLine` | `Ctrl+G` |
| Go to symbol | `edit.goToSymbol` | `Ctrl+Shift+O` |
| Go back | `go.back` | `Alt+Left` |
| Go forward | `go.forward` | `Alt+Right` |
| Find | `edit.find` | `Ctrl+F` |
| Replace | `edit.replace` | `Ctrl+H` |
| Find in files | `search.findInFiles` | `Ctrl+Shift+F` |
| Replace in files | `search.replaceInFiles` | `Ctrl+Shift+H` |
| Toggle comment | `edit.toggleLineComment` | `Ctrl+/` |
| Indent line | `edit.indentLines` | `Ctrl+]` |
| Outdent line | `edit.outdentLines` | `Ctrl+[` |
| Move line up | `edit.moveLinesUp` | `Alt+Up` |
| Move line down | `edit.moveLinesDown` | `Alt+Down` |
| Delete line | `edit.deleteLines` | `Ctrl+Shift+K` |
| Join lines | `edit.joinLines` | `Ctrl+J` |
| Add next occurrence | `edit.addSelectionToNextFindMatch` | `Ctrl+D` |
| Select all occurrences | `edit.selectAllOccurrences` | `Ctrl+Shift+L`, `Alt+F3` |
| Add cursor above | `edit.insertCursorAbove` | `Ctrl+Alt+Up` |
| Add cursor below | `edit.insertCursorBelow` | `Ctrl+Alt+Down` |
| Format document | `edit.formatDocument` | `Shift+Alt+F` |
| Toggle bookmark | `edit.toggleBookmark` | `Ctrl+F2` |
| Next bookmark | `edit.nextBookmark` | `F2` |
| Previous bookmark | `edit.previousBookmark` | `Shift+F2` |
| Toggle Explorer | `view.toggleExplorer` | `Ctrl+B` |
| Reading view of the tab | `view.toggleReading` | `Ctrl+Alt+R` |
| Preview to the side | `view.togglePreview` | `Ctrl+Shift+V` |
| Toggle Terminal | `view.toggleTerminal` | `Ctrl+Shift+T`, `` Ctrl+` `` |
| Reader Mode | `view.toggleViewOnly` | `Ctrl+Alt+V` |
| Focus editor | `view.focusEditor` | `Ctrl+1` |
| Focus Preview | `view.focusPreview` | `Ctrl+2` |
| Focus Terminal | `view.focusTerminal` | `Ctrl+3` |
| Next pane | `view.focusNextPane` | `F6` |
| Previous pane | `view.focusPreviousPane` | `Shift+F6` |
| Split editor | `view.splitEditor` | `Ctrl+\` |
| Show all editors | `view.showAllEditors` | `Ctrl+K, Ctrl+P` |
| Toggle word wrap | `view.toggleWordWrap` | `Alt+Z` |
| Zoom in (the Preview, while it has focus) | `view.zoomIn` | `Ctrl++`, `Ctrl+=` |
| Zoom out | `view.zoomOut` | `Ctrl+-` |
| Reset zoom | `view.zoomReset` | `Ctrl+0` |
| Run active file | `terminal.runActiveFile` | `F5` |
| Run selection | `terminal.runSelection` | `F9` |
| Open in Terminal | `terminal.openActiveFileFolder` | `Ctrl+Alt+T` |
| Add to agent in Terminal | `terminal.addToAgent` | `Ctrl+Alt+K` |
| Next problem in Terminal output | `terminal.nextProblem` | `F8` |
| Previous problem in Terminal output | `terminal.previousProblem` | `Shift+F8` |
| Maximize Terminal | `terminal.toggleMaximized` | `Ctrl+Shift+M` |
| New Terminal tab | `terminal.newTab` | `` Ctrl+Shift+` `` |
| Close Terminal tab | `terminal.closeTab` | `Ctrl+Shift+W` |
| Select color theme | `theme.select` | `Ctrl+K, Ctrl+T` |
| Keyboard Shortcuts | `help.keyboardShortcuts` | `Ctrl+K, Ctrl+S` |
| Documentation | `help.documentation` | `F1` |

## Privacy

Euklid Editor collects nothing: no telemetry, no analytics, no accounts, no update check, and no network requests of its own (the optional Claude Code link only listens on this computer, `127.0.0.1`). Your settings, open tabs and unsaved-change backups stay in your Windows user profile. The Preview renders offline and blocks the network. The Terminal runs the shell you choose with your own permissions, so what you run there, an AI agent included, can reach the network like any program you start. A link opens in your browser only after you confirm. The full statement is in the privacy file of the project.

## Troubleshooting

- **The Preview or the Terminal does not appear.** They need the Microsoft Edge WebView2 Runtime, which Windows 11 includes; on Windows 10 install it from Microsoft. Markdown without diagrams, PDF, images and CSV do not need it.
- **My AI agent is not in the New Tab menu.** The menu lists the agents whose command is found on the `PATH`, and looks again each time it opens, so an agent installed while Euklid Editor runs (`npm install -g`, `winget`) shows up without a restart. An installer that adds a folder to the `PATH` takes effect for new Terminal tabs too. If the agent still does not appear, check that its command runs in a new Terminal tab.
- **Claude Code does not show "Euklid Editor" in `/ide`.** Start Claude Code from a Terminal tab of Euklid Editor, not from another window, and check that **Settings → Shell → Claude Code** is on. The setting applies to tabs started afterwards.
- **Export as PDF is greyed out.** It works on Markdown documents only; open the `.md` file and try again.
- **A shortcut does nothing.** Another command may have taken the key in `keybindings.json`; the status bar reports problems in that file when it loads. **Keyboard Shortcuts** (`Ctrl+K Ctrl+S`) shows what each key does now.
- **A file opens as strange characters or as raw bytes.** It is not valid UTF-8, UTF-16 or UTF-32 text. Use the encoding in the status bar to reopen it as a Windows code page.
- **A save says the file changed on disk.** Another program wrote it after you opened it. Choose to overwrite it, reload it, or save under another name.
- **Compare says a file is too different or too large.** Compare Files handles text files up to 5 MiB that share some lines; for anything else open both files and look at them side by side with **Split Editor**.
- **Windows warns about the download.** The GitHub downloads are not code-signed, so Defender SmartScreen asks you to confirm; the Microsoft Store version has no warning.
- **Start fresh.** **Reset Settings** in the Command Palette restores the defaults and keeps your files and folder.
- **Report a problem:** the link in Help → About Euklid Editor, or <https://github.com/Duclevn/EuklidEditor/issues>.

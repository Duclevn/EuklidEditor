# Euklid Editor User Guide

You can edit files, preview documents and run commands in one window.
Press `F1` or choose **Help → User Guide** to open this guide offline.
Press `Ctrl+F` to search the guide, or jump to [Terminal](#terminal) or [Working with AI agents](#working-with-ai-agents).

## Quick start

1. Choose **File → Open Folder…** to see your files in the Explorer.
2. Press `Ctrl+N` to start a new file.
3. Type `# My notes`, press `Enter` twice and add a few lines.
4. Press `Ctrl+S` and save the file as `notes.md` in your folder.
5. Click the file’s tab with **Read mode** on to see your heading. Turn the switch off to edit.
6. Press `Ctrl+Shift+B` to keep the Preview beside your text as you type.
7. Choose **File → Export as PDF…** to save a copy you can share.
8. Press `Ctrl+Shift+T` to open the Terminal. Press `Ctrl+1` to return to the editor.

## Getting started

- Press `Ctrl+O` to open a file or drag it onto the window. Use `Ctrl+R` to reopen recent files and folders.
- Press `Ctrl+P` and type part of a file name. Add a line number, as in `notes.md:12`, to jump straight there.
- Press `Ctrl+Shift+P` and type a few words to find a command in the Command Palette.
- By default, your open tabs and unsaved changes come back when you restart Euklid Editor.

## Editing

- Select a word and press `Ctrl+D` to add the next match. Type once to change both. Use `Ctrl+Shift+L` to select all matches.
- Move a line with `Alt+Up` or `Alt+Down`. Use **Edit → Line** to sort lines or remove duplicates.
- In Markdown, `Enter` continues lists and quotes. Use **Edit → Markdown** to format a table or check off a task.
- Press `Shift+Alt+F` to format JSON, XML or SVG. Click the encoding or line endings in the status bar to change them.
- When another program changes a file you have open, Euklid Editor reloads it if you have no unsaved edits. Marks beside the text show added, changed and deleted lines until you save.

## Find and Replace

- Press `Ctrl+F` to find text in the current file or `Ctrl+H` to replace it. You can match case, whole words or a regular expression.
- Press `Ctrl+G` in the editor to jump to a line. Use `Ctrl+Shift+O` to find a symbol in the file.

## Explorer and Find in Files

- Press `Ctrl+B` to show or hide the Explorer. Right-click a file to rename it or drag it into another folder.
- Press `Ctrl+Shift+F` to search the open folder. Use `*.md` in **Files to include** to search just Markdown files.
- Press `Ctrl+Shift+H` to replace across files. Review the changes and press `Delete` on a result to leave it out.
- Check the list before you confirm. You can undo changes in open files. Changes to closed files are saved immediately and cannot be undone.

## Read mode

**Read mode** starts on. Use the title bar switch or `Ctrl+Alt+R` to change it for the whole window. Tabs with a Preview show the rendered document. New files and code stay editable.

Find, Go to Line and links to a line show the text in that tab temporarily. Click **Back to reading** or click the tab again to return. Switching away and back also works. In PDFs, `Ctrl+F` searches the pages.

## Live preview

Click **Live preview** above the text or press `Ctrl+Shift+B` to see the result beside your edits. Opening Live Preview turns off Read mode. For an unsaved Markdown draft, first choose **Markdown** in the status bar. Each tab remembers its own Live Preview. Close it with **×** in the Preview header. Turning Read mode on closes all Live Previews.

Double-click a Markdown Preview to jump to the source line. Hold `Ctrl` and scroll over the Preview to zoom. **File → Export as PDF…** includes unsaved Markdown edits.

Preview supports Markdown with diagrams and math, PDFs, images, CSV and TSV tables, HTML pages with scripts off, diagrams and OpenAPI documents.

## Document Only

Press `F11` or `Ctrl+Alt+V` to fill the window with the Preview or read-only text. Press the same keys again or click **Back to Workspace** to restore the tabs, Explorer and Terminal.

## Terminal

- Press `Ctrl+Shift+T` to show or hide the Terminal. Click **+** for another tab or the arrow beside it to choose a shell.
- Choose **Run → Move Terminal to the Right** for a full-height column. Use `Ctrl+Shift+M` to maximize or restore the Terminal.
- Press `Ctrl+V` to paste. If the shell could run each line as you paste, you'll be asked to confirm a multiline paste.
- From the editor, press `F5` to run a supported file or `F9` to run selected text. Use `Ctrl+Alt+T` to open a Terminal in the file's folder.
- Use `Ctrl+click` on a file path or web link in the output. Web links open in your browser after you confirm.
- Press `Ctrl+1` to focus the editor first, since the shell keeps `F8`. Use `F8` and `Shift+F8` to step through problems like `main.cpp:42` in the last command's output.
- If a command writes a file such as `report.pdf` or `notes.md` and prints its path, choose **Open in Preview** to see the result in Read mode or beside the text in Live Preview.
- After **File → Open Folder…**, choose **Change Folder** to switch idle tabs to that folder with `cd`. Only tabs at an empty prompt move. **Do this every time** remembers your choice.

## Working with AI agents

Install your agent separately. In the Terminal, click the arrow beside **+** to open the New Tab menu. Choose an installed agent such as Claude Code, Codex, opencode, Copilot CLI, Gemini CLI or Pi.

### Add to Agent

- Right-click a file or folder in the Explorer, or right-click an editor tab. Choose **Add to Claude Code** or the matching command for your agent. If several agents are running, pick one from the submenu.
- Right-click selected text in the editor and choose **Add Selection to Claude Code**. You can also press `Ctrl+Alt+K` to add the selection, or the current file if nothing is selected.
- In Markdown Preview, right-click a selection to add its source lines. With no selection, choose **Add Shown Lines to Claude Code**. For Markdown with diagrams or math, select the text in the editor instead.
- Claude Code shows a reference such as `@notes.md#L5-9` at the prompt. If the file has unsaved edits, the editor quotes your selection. Add your question and press `Enter` to send it.
- For a saved file, **Run → Insert File Reference in Terminal** puts the path and any selected line numbers at the prompt. **Run → Add Note to Terminal** adds a one-line note about the selection or current line.

### Edit prompts and review changes

- In Claude Code or Codex, press `Ctrl+G` to open your prompt in an editor tab. Save with `Ctrl+S`, then close the tab to return the edited prompt to the agent.
- When Claude Code opens a review window, compare the changes. Choose **Accept** to apply and save them or **Reject** to leave the file alone. Automatic edits can skip review.
- While the agent has focus, it gets shortcuts such as `Ctrl+F`. You can still hide the Terminal (`` Ctrl+` `` or `Ctrl+Shift+T`), focus the editor (`Ctrl+1`) or maximize and restore the Terminal (`Ctrl+Shift+M`).

## Tools menu

- Choose **Compare Files…** and pick a second file. The comparison includes unsaved edits. Press `F7` or `Shift+F7` to move between differences.
- Choose **Compare with Version Before Reload** to see what changed when a file reloaded.
- **Base64 Encode**, **Base64 Decode**, **URL Encode** and **URL Decode** work on your selections or the whole file if nothing is selected. In URL Decode, a `+` stays a `+`.
- Press `Ctrl+Z` to undo a conversion in one step.

## Settings and keyboard shortcuts

- Open **File → Settings…** (`Ctrl+,`). Choose a theme in **General**, change fonts in **Editor** or **Terminal**, and pick your default shell in **Shell**.
- **Help → Keyboard Shortcuts** lists your current keys. To change one, choose **File → Edit Keyboard Shortcuts (JSON)**. Save `keybindings.json` to apply your changes.

## Keyboard shortcuts

These are the defaults. For a two-part shortcut such as `Ctrl+K, Ctrl+O`, press `Ctrl+K`, release it, then press `Ctrl+O`. Use the command ID when you change a shortcut.

| Action | Command ID | Default keys |
|---|---|---|
| New file | `file.new` | `Ctrl+N` |
| Open file | `file.open` | `Ctrl+O` |
| Open folder | `workspace.openFolder` | `Ctrl+K, Ctrl+O` |
| Open recent | `file.openRecent` | `Ctrl+R` |
| Save | `file.save` | `Ctrl+S` |
| Save as | `file.saveAs` | `Ctrl+Shift+S` |
| Reopen closed editor | `file.reopenClosed` | `Ctrl+K, Ctrl+Shift+T` |
| Settings | `settings.open` | `Ctrl+,` |
| Command Palette | `commandPalette.open` | `Ctrl+Shift+P` |
| Go to file | `workspace.quickOpen` | `Ctrl+P` |
| Go to line | `edit.goToLine` | `Ctrl+G` |
| Go to symbol | `edit.goToSymbol` | `Ctrl+Shift+O` |
| Find | `edit.find` | `Ctrl+F` |
| Replace | `edit.replace` | `Ctrl+H` |
| Find in files | `search.findInFiles` | `Ctrl+Shift+F` |
| Replace in files | `search.replaceInFiles` | `Ctrl+Shift+H` |
| Toggle comment | `edit.toggleLineComment` | `Ctrl+/` |
| Move line up | `edit.moveLinesUp` | `Alt+Up` |
| Move line down | `edit.moveLinesDown` | `Alt+Down` |
| Add next occurrence | `edit.addSelectionToNextFindMatch` | `Ctrl+D` |
| Select all occurrences | `edit.selectAllOccurrences` | `Ctrl+Shift+L`, `Alt+F3` |
| Format document | `edit.formatDocument` | `Shift+Alt+F` |
| Toggle Explorer | `view.toggleExplorer` | `Ctrl+B` |
| Read Mode | `view.toggleReading` | `Ctrl+Alt+R` |
| Live Preview | `view.togglePreview` | `Ctrl+Shift+B` |
| Document Only | `view.toggleViewOnly` | `Ctrl+Alt+V`, `F11` |
| Back to Reading | `view.backToReading` | Unassigned |
| Toggle Terminal | `view.toggleTerminal` | `Ctrl+Shift+T`, `` Ctrl+` `` |
| Focus editor | `view.focusEditor` | `Ctrl+1` |
| Focus Preview | `view.focusPreview` | `Ctrl+2` |
| Focus Terminal | `view.focusTerminal` | `Ctrl+3` |
| Split editor | `view.splitEditor` | `Ctrl+\` |
| Toggle word wrap | `view.toggleWordWrap` | `Alt+Z` |
| Run active file | `terminal.runActiveFile` | `F5` |
| Run selection | `terminal.runSelection` | `F9` |
| Open Active File's Folder in Terminal | `terminal.openActiveFileFolder` | `Ctrl+Alt+T` |
| Add to Agent in Terminal | `terminal.addToAgent` | `Ctrl+Alt+K` |
| Next problem in Terminal output | `terminal.nextProblem` | `F8` |
| Previous problem in Terminal output | `terminal.previousProblem` | `Shift+F8` |
| Maximize Terminal | `terminal.toggleMaximized` | `Ctrl+Shift+M` |
| New Terminal tab | `terminal.newTab` | `` Ctrl+Shift+` `` |
| Close Terminal tab | `terminal.closeTab` | `Ctrl+Shift+W` |
| Compare Files… | `tools.compare` | Unassigned |
| Keyboard Shortcuts | `help.keyboardShortcuts` | `Ctrl+K, Ctrl+S` |
| User Guide | `help.documentation` | `F1` |

## Privacy

Euklid Editor collects no telemetry. Your settings and unsaved edits stay on your computer. Preview works offline. Agents and other programs you run in the Terminal can use the network.

## Troubleshooting

- **Can't type in a document?** Click **Back to Workspace** if you’re in Document Only, then turn off **Read mode**.
- **Terminal, diagrams or math missing?** Install the Microsoft Edge WebView2 Runtime.
- **Agent missing from New Tab?** Reopen the menu after installing the agent. If it's still missing, check that its command runs in a new Terminal tab.
- **`Ctrl+G` opens a different editor?** Check whether your shell already specifies an editor. The Terminal uses `euklid-wait` by default and respects your choice.
- **Claude Code won't connect?** Turn on **Let Claude Code connect to this editor** in **Settings → Shell**. Start Claude Code in a new Terminal tab.
- **A file changed while you were editing?** Use **File → Save As…** to keep your edits in a separate file before comparing the two.

You can [report an issue on GitHub](https://github.com/Duclevn/EuklidEditor/issues).

# Claude Launcher — downloads

Created by [freecodespot.com](https://freecodespot.com) · MIT license (see `LICENSE`).

Claude Launcher is a Windows desktop app that runs your [Claude Code](https://claude.com/claude-code)
projects from one window: a project registry (`projects.json`), workspaces to group projects
(for example *Work* and *SideQuest*), one embedded PowerShell terminal tab per project, a usage
panel, crash recovery (`claude --resume` after an unexpected exit) and an automatic session
hand-over when a tab is closed.

This repository only hosts the **release builds**. Download the latest version from the
[Releases](../../releases/latest) page.

## Install

1. Download `ClaudeLauncher.exe` (portable, self-contained, no .NET install needed) or the `.zip`
   from the latest release.
2. Put it anywhere, for example next to a `claude-config` folder, and run it. On the first run it
   either finds an existing `claude-config` folder or offers to generate one from templates.
3. Optional: check the file against `SHA256SUMS.txt` with `certutil -hashfile ClaudeLauncher.exe SHA256`.

The exe is not code-signed, so Windows SmartScreen may show "Windows protected your PC" the first
time; choose *More info* → *Run anyway*.

## AI Assistant

A panel on the right of the window for thinking a task through before you hand it to Claude Code. It uses **OpenAI** (or an OpenAI-compatible endpoint) or **Anthropic** with **your own API key**, billed by that provider and separate from your Claude Code sign-in.

### Set it up

1. Open **Settings → AI Assistant**, choose the provider, paste your API key and click **Test connection**.
2. Open the panel with **AI Assistant** in the toolbar or Ctrl+Shift+A.

### What it does

- **Discuss and draft prompts.** Chat about a task, then **Draft prompt**. **Insert into Claude** types it into a terminal for you to review; **Send to Claude** also presses Enter.
- **Attach files.** Images, PDFs and text files, by button, paste or drag and drop.
- **Plan with Claude.** The Assistant questions Claude Code about your code in a planning tab that cannot edit files, until it can write a plan. Commands run only with your approval, including answers you chose to remember.
- **Plan runs.** The Assistant works through a saved plan in a terminal, one message at a time. You approve each message unless you turn on auto-approve.
- **Consulted by Claude Code** (off by default). Claude Code can ask the Assistant about your preferences and earlier decisions.

### Good to know

- Project documents are sent to your provider only for projects you turn on. For those, the recent conversation of the chosen Claude tab is included by default; it can contain code, so switch it off for sensitive work.
- API keys are stored encrypted for your Windows account.

## Multiple Claude accounts

Use more than one Claude account in the launcher, for example *Work* and *Personal*, each in its own terminals at the same time. Your existing sign-in stays as it is: it is listed as **Windows account** and is the default.

**Needs** Claude Code 2.1.268 or newer. The Accounts page can install or update it.

### Add an account

1. Click **Accounts** in the toolbar.
2. Click **Add account** and give it a name.
3. Click **Sign in** on the new account. A console window opens and your browser asks you to sign in to Claude. Sign in with the account you want to add; if the browser is already signed in to another one, switch there first.
4. Close the console window when it has finished. The account shows **Signed in**.

### Use it

- Pick the account in the toolbar, then launch a project. The choice applies to terminals started **from then on**; terminals already running keep their account.
- **Make default** sets the account the launcher starts with.
- `ClaudeLauncher.exe --account "Work"` starts the launcher on a given account, so two launcher windows can use two accounts.
- On the Accounts page you can also check sign-ins, rename, sign out and remove accounts. Removing an account deletes its sign-in, settings and conversation history on this PC.

### Good to know

- An added account starts clean: your personal `~\.claude` skills, agents, hooks, MCP servers, plugins, `CLAUDE.md` and history are not copied to it, and Claude asks you to trust each folder again.
- Signing out the **Windows account** also signs out your own terminals outside the launcher.
- The launcher never reads or copies your sign-in details. Claude Code stores them in the account's folder under `%LOCALAPPDATA%\ClaudeLauncher\accounts`, protected by Windows file permissions.
- The usage panel is shown for the Windows account only.
- Sign-in uses a Claude subscription. A sign-in does not move to another PC.

## Requirements

- Windows 10 version 1809 or later, 64-bit.
- [Claude Code](https://claude.com/claude-code) installed (`claude` on the PATH).
- Windows PowerShell 5.1 (included in Windows) or PowerShell 7.

## Support

Open an issue in this repository. Please include the log file from
`%LOCALAPPDATA%\ClaudeLauncher\logs\`.

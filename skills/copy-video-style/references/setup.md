# Getting a computer ready (once)

The kit needs two free tools, and a third if the user wants to paste links:

- **Node.js** (version 22 or newer): runs the helper script and the engine that renders the example video.
- **ffmpeg** (with **ffprobe**): cuts, reads, and writes video.
- **yt-dlp** (optional): downloads the reference video from a link. Without it, the user saves the video and drags the file into the chat canvas.

Everything else (HyperFrames `0.9.40` and its headless render browser) downloads automatically the first time it's used.

Walk the person through setup one step at a time. Explain what each step does in one sentence, run what you can yourself (ask first), and tell them exactly what to click or type for anything you can't do (a password prompt or installer window). Verify each tool worked before moving on.

## macOS

1. **Homebrew** (the standard package manager for macOS). Check with `brew --version`.
   - If missing, tell them: "This installs Homebrew, the free tool Macs use to install video tools like these. It will ask for your Mac password, which you type yourself (nothing shows as you type — that's normal)." They run this in Terminal themselves because it asks for their password:
     ```bash
     /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
     ```
     At the end Homebrew prints two or three "Next steps" lines starting with `echo` and `eval` — have them run those too (or run them from what they paste back), then check `brew --version` again.
2. **Node, ffmpeg, and yt-dlp** (one command — you can run it after asking):
   ```bash
   brew install node ffmpeg yt-dlp
   ```
   It takes a few minutes.
3. Verify: `node --version` (v22 or higher) and `ffmpeg -version`.

## Windows

1. **Node, ffmpeg, and yt-dlp** with `winget` (built into Windows 10 and 11). You can run these after asking:
   ```powershell
   winget install --id OpenJS.NodeJS.LTS -e --accept-source-agreements --accept-package-agreements
   winget install --id Gyan.FFmpeg -e --accept-source-agreements --accept-package-agreements
   winget install --id yt-dlp.yt-dlp -e --accept-source-agreements --accept-package-agreements
   ```
   If Windows asks "Do you want to allow this app to make changes?", they click **Yes**.
2. **Restart so Windows finds the new tools:** have them close Google Antigravity completely and reopen it (freshly installed tools only appear on PATH in a new window). Then continue in this chat or start a new one and say "continue the setup".
3. Verify: `node --version` (v22 or higher) and `ffmpeg -version`.

No `winget`? Have them install Node from https://nodejs.org (the LTS button). For `ffmpeg`, walk them through downloading the "release essentials" zip from https://www.gyan.dev/ffmpeg/builds/, unzipping it somewhere permanent (such as `C:\ffmpeg`), adding its `bin` folder to `PATH`, and restarting Antigravity.

## Linux

```bash
sudo apt install nodejs ffmpeg      # Ubuntu / Debian (verify node is 22+; if not, use nvm or nodesource.com)
sudo dnf install nodejs ffmpeg      # Fedora
pipx install yt-dlp                 # optional, for links (or: sudo apt install yt-dlp)
```

## Then run the full check

```bash
node SKILL_DIR/scripts/style.mjs check
```

If the only ❌ is **Render browser**, tell them it's a one-time ~200 MB download and run:

```bash
node SKILL_DIR/scripts/style.mjs check --fix
```

When it prints `All set`, return to Step 2 of `SKILL.md`.

## If an install fails

- **"command not found" right after installing:** the shell/window is older than the install. Close and reopen Google Antigravity (Windows), or run Homebrew's "Next steps" lines (macOS).
- **Homebrew asks for Xcode Command Line Tools:** let it install them via the system prompt, then re-run the Homebrew line.
- **Something fails twice:** stop, explain the error in plain words, and point them to the official page (https://nodejs.org, https://ffmpeg.org, https://brew.sh, https://github.com/yt-dlp/yt-dlp).

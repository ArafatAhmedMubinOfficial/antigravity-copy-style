# Copy any video's editing style with Google Antigravity

An unofficial Google Antigravity port of [claude-copy-style](https://github.com/jasonc00person/claude-copy-style) by Jason Cooperson.

Paste in any video whose editing you love (a YouTube, Instagram, or TikTok link, or a video file). Google Antigravity studies it frame by frame like an editor would, writes down exactly what makes the style, then builds a brand new example video in that style to prove it got it.

No editing skills needed. No code. Antigravity does the work and explains anything you need to do in plain words.

## What you get

- **A style card (`style-card.md`).** One page that names the style: the colours (exact hex codes), the fonts, how things move on and off screen, how fast it cuts, where everything sits, and the editor's signature moves.
- **An example video (`renders/example.mp4`).** Up to 20 seconds, with brand new words and graphics built in that style. Not a copy of their video: your topic, their look.

## What you need

- **Google Antigravity** (Antigravity 2.0 desktop app, Antigravity IDE, or the `agy` CLI).
- **A Mac, Windows PC, or Linux machine.**
- **A video whose style you want** (a link or a file).

Your computer also needs a couple of free video tools: **Node.js 22+** and **ffmpeg** (plus **yt-dlp** if you want to paste links). If they are missing, Antigravity spots it and walks you through installing them in about 5 minutes.

## Get started

### Option 1: Open this folder as a project (fastest)

Open `antigravity-copy-style` directly in Antigravity 2.0, Antigravity IDE, or run `agy` inside it. Antigravity automatically discovers `AGENTS.md` and the `copy-video-style` skill via `.agents/skills.json` — no extra copying needed.

Then ask:

```text
Check if my computer is ready to copy a video style.
```

Once it says you're all set, paste a link:

```text
Copy this style: https://www.youtube.com/watch?v=...
```

Or drag and drop a video file into the chat canvas and say "copy this style". Antigravity asks what the example should be about (or picks something for you), then gets to work. Plan on 15 to 30 minutes for a full study and render.

### Option 2: Install as a global Antigravity plugin

Copy this whole folder into your global plugins directory so it works in every project and can be toggled on or off in **Skills & Customizations**:

- **macOS / Linux:**
  ```bash
  cp -r antigravity-copy-style ~/.gemini/config/plugins/antigravity-copy-style
  ```
- **Windows (PowerShell):**
  ```powershell
  Copy-Item -Recurse antigravity-copy-style "$env:USERPROFILE\.gemini\config\plugins\antigravity-copy-style"
  ```

Reload or start a new chat turn and the **Copy Video Style** plugin loads automatically. (Its bundled `rules/AGENTS.md` is scoped strictly to video style copying so it stays out of the way in unrelated chats.)

### Option 3: Install as a standalone personal skill

If you only want the skill folder without the plugin wrapper, copy `skills/copy-video-style` into:

- **macOS / Linux:** `~/.gemini/config/skills/copy-video-style`
- **Windows:** `%USERPROFILE%\.gemini\config\skills\copy-video-style`

## How it works

1. **Brings the video in.** Downloads it (or reads your local file) and cuts up to 60 seconds of it to study — the first minute unless you name another starting point.
2. **Reads it frame by frame.** Uses `scripts/style.mjs` (`ffmpeg` + `ffprobe`) to measure cuts, extract dominant hex colours, and render contact sheets (starting wide at 1–2 fps, then 12 fps bursts around key moves) plus full-size stills. Antigravity inspects those image files directly to count exact timings and layout shares.
3. **Writes the style card.** Fills out `style-card.md` with the look, motion, rhythm, layout, and up to three signature moves, grounded in real numbers.
4. **Builds the example from scratch** with [HyperFrames](https://github.com/heygen-com/hyperframes) (pinned to `0.9.40`), turning an HTML + GSAP composition into MP4. Antigravity checks snapshot contact sheets against the reference stills before rendering.

Everything runs locally on your machine. The example never uses the reference's footage, words, logos, or people: it copies the style, not the content.

Want a tweak? Just say it: "make the text bigger", "use my brand colours", "faster". Antigravity updates the composition and renders again.

## Folder layout

```text
antigravity-copy-style/
├── .agents/
│   └── skills.json              # Auto-exposes ./skills in workspace sessions
├── AGENTS.md                    # Workspace-level instructions for Antigravity
├── plugin.json                  # Antigravity plugin manifest
├── rules/
│   └── AGENTS.md                # Scoped rule used when installed as a plugin
├── skills/
│   └── copy-video-style/
│       ├── SKILL.md             # Main Antigravity skill instructions
│       ├── references/
│       │   ├── setup.md         # macOS, Windows, and Linux setup guide
│       │   └── style-card.md    # One-page style card template
│       ├── resources/
│       │   └── template.html    # HyperFrames + GSAP starter template
│       └── scripts/
│           └── style.mjs        # Reference study & HyperFrames render CLI
├── LICENSE                      # MIT License (Jason Cooperson, 2026)
└── README.md
```

## What this version doesn't do

Matching the scope of the upstream free `claude-copy-style` skill, this tool copies a style and proves it with one example. It doesn't:

- edit your own videos or apply the style to your raw footage
- save the style as a preset that edits every video you make
- study more than one minute of a video at a time
- make an example longer than 20 seconds
- cut, caption, add sound effects or music, or connect to Premiere, Final Cut, DaVinci Resolve, or CapCut

The upstream full system created by Jason Cooperson (originally built for Claude) lives at [skool.com/leveragelab](https://www.skool.com/leveragelab/about).

## If something goes wrong

Tell Antigravity what happened. It knows how to handle missing tools, blocked downloads, lint issues, and failed renders. If a link won't download (Instagram and TikTok sometimes block automated downloads), save the video to your computer and drag the file into the chat instead.

You can run the full setup check manually at any time:

```bash
node skills/copy-video-style/scripts/style.mjs check
```

## For Antigravity: installing globally

1. Ask the user whether they prefer installing as a global **plugin** (`~/.gemini/config/plugins/antigravity-copy-style`) or a standalone **skill** (`~/.gemini/config/skills/copy-video-style`).
2. Copy this folder (for plugin mode) or `skills/copy-video-style` (for standalone skill mode) into the chosen location without modifying or removing this workspace folder. Do not copy any `reference/`, `study/`, or `renders/` folders if present.
3. Read `SKILL.md` from the installed path and run Step 1 (`node <SKILL_DIR>/scripts/style.mjs check`) right away.
4. Note for plugin mode: in the installed plugin directory, tell the user they can manage it from `[Copy Video Style](customization://antigravity-copy-style)`.

## Credits

- Original skill and kit: [Jason Cooperson](https://www.youtube.com/@jasoncooperson) ([claude-copy-style](https://github.com/jasonc00person/claude-copy-style), MIT licensed — note that the upstream `LICENSE` file retains a reference to a `.claude/skills/video-effects/kit/assets/fonts/` path that is not part of this repository).
- Rendering: [HyperFrames](https://github.com/heygen-com/hyperframes) (Apache 2.0), pinned to `0.9.40`.
- Downloads: [yt-dlp](https://github.com/yt-dlp/yt-dlp).
- Adapted for Google Antigravity. Not affiliated with Google or Anthropic.

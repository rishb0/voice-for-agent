# voice-for-agent

Output-only text-to-speech for AI agents. The agent writes its answer; this
tool reads a short clean summary aloud and leaves the full answer on screen.
There is no microphone, no speech-to-text, and no realtime duplex chat.

- Primary engine: `edge-tts` (online, natural neural voices).
- Offline fallback: `piper` with a local voice model.
- Playback: `mpv`, then `ffplay`, then `paplay`/`aplay`.
- Three ways to speak: an MCP tool inside the agent, a CLI, and an optional
  double-tap Ctrl hotkey that works in any app.
- No API keys, GPU, paid service, or cloud account.

Two ways in:

- Want the agent to talk in chat? Paste one prompt from [Ask your agent to
  install it](#ask-your-agent-to-install-it) and let it do the work.
- Want to try the command line first? Run `bash install.sh`, then
  `bash menu.sh speak "It works."`.

## Contents

1. [What do you want?](#what-do-you-want)
2. [How it works](#how-it-works)
3. [Requirements](#requirements)
4. [Ask your agent to install it](#ask-your-agent-to-install-it)
5. [Install the agent voice](#install-the-agent-voice)
6. [What is installed?](#what-is-installed)
7. [Speak from the command line](#speak-from-the-command-line)
8. [Add the desktop hotkey](#add-the-desktop-hotkey)
9. [Using the service with systemctl](#using-the-service-with-systemctl)
10. [Voices](#voices)
11. [Configuration](#configuration)
12. [CLI reference](#cli-reference)
13. [MCP server](#mcp-server)
14. [Agent rules and skill](#agent-rules-and-skill)
15. [Update](#update)
16. [Uninstall](#uninstall)
17. [Files and layout](#files-and-layout)
18. [Tests](#tests)
19. [Troubleshooting](#troubleshooting)
20. [Platform support](#platform-support)
21. [Privacy and security](#privacy-and-security)
22. [Limits](#limits)
23. [Voice models and licensing](#voice-models-and-licensing)
24. [Publish to GitHub](#publish-to-github)

## What do you want?

There are two parts. They are installed, checked, and removed separately.

| | Agent voice | Desktop hotkey |
|---|---|---|
| What you get | the agent reads short summaries aloud in chat | select text in any app, tap Ctrl twice, hear it |
| Installed by | `bash install.sh` and an MCP registration | `bash menu.sh service install` |
| Needs | `.venv`, a voice model, an audio player | agent voice, plus systemd and the `input` group |
| Works with the agent closed | no | yes |
| Only sudo step | none | `usermod -aG input` and a log out |

Three things to know before you start:

1. A plain `bash install.sh` installs the **agent voice only**. Double-tap Ctrl
   does nothing until you add the desktop hotkey.
2. The hotkey is an add-on. Adding or removing it never downloads voices again
   and never touches `.venv/` or `config.json`.
3. "Global" means two different things in this project, so this README spells
   them out: **registered for all projects** is an MCP scope, **works in every
   app** is the hotkey.

## How it works

The chat path:

```text
you ask something
      |
      v
agent writes the full answer ------------------> stays on your screen
      |
      | calls MCP tool speak("2-4 sentence summary")
      v
mcp_server.py   speak / stop_speaking ---------> returns "queued" at once
      |
      v  spawns one detached worker process
speak.py --worker   (text arrives on stdin)
   clean -> trim -> chunk -> synth -> play -> delete audio
     |        |       |       |        |
     |        |       |       |        +- mpv -> ffplay -> paplay/aplay
     |        |       |       +- edge-tts .mp3, piper .wav if offline
     |        |       +- about 200 chars per chunk, cut on sentences
     |        +- 1200 chars, then "The rest is on screen."
     +- drops code blocks, markdown, URLs, paths, hashes, tables, emoji
```

The desktop path:

```text
you select text in any app, tap Ctrl Ctrl
      |
      v
hotkey.py   (systemd user service, runs for the whole session)
   reads /dev/input/event* directly, no desktop shortcuts
   two clean Ctrl taps inside 450 ms
   Ctrl+C, Ctrl+V, Ctrl+Z never count
   stores zero keystrokes
      |
      v
bash menu.sh toggle
   speaking?  --> stop
   idle?      --> read selection (primary, then clipboard)
                  and run the same speak.py pipeline above
```

Three doors, one engine:

```text
                +----------- shared engine (installed once) -----------+
                |  speak.py, config.json, .venv, voices, audio player  |
                |  .run/speech.lock   one queue                        |
                |  .run/generation    one stop button                  |
                +------^------------------^------------------^---------+
                       |                  |                  |
             MCP speak()          double-tap Ctrl       menu.sh speak
             (lives inside        (lives without        (terminal only)
              the agent)           the agent)
```

| Piece | Role |
|---|---|
| `speak.py` | the engine: clean, trim, chunk, synthesize, play, queue, stop |
| `mcp_server.py` | exposes `speak` and `stop_speaking` to the agent over stdio |
| `hotkey.py` | double-tap Ctrl detector, runs as a user service |
| `menu.sh` | one entry point for people and agents: speak, status, service, test |
| `install.sh` | idempotent setup of the shared engine, never uses sudo |

Two behaviours follow from the shared engine:

- Speech is serialized. A second job waits for the first unless you call `stop`.
- There is one stop button. Double-tap Ctrl while the agent is speaking stops
  the agent's speech, and `stop_speaking` stops speech the hotkey started.

A sentence already being spoken finishes even if the agent closes, because the
worker is spawned detached.

## Requirements

Needed for both parts:

- Linux with working audio output. Tested on Debian/Kali-style Linux and WSL.
- Python 3.10-3.13. Python 3.14 is not supported by the pinned
  piper/onnxruntime stack.
- One playback program: `mpv` (preferred), `ffplay` (from FFmpeg), `paplay`, or
  `aplay`.
- Network access for the first install and for `edge-tts`. The piper fallback
  works offline after the voice model is installed.

Needed only for the desktop hotkey:

- `systemd` user services, available on any modern desktop Linux.
- Membership in the `input` group, so the service can read `/dev/input`.
- `wl-clipboard` on Wayland, or `xclip` on X11, to read the selected or copied
  text. On Wayland, `wl-clipboard` is strongly recommended: X11 tools cannot see
  selections made in native Wayland apps.

`install.sh` never runs `sudo`. If a system package is missing, it prints the
`apt` command for you to run yourself.

## Ask your agent to install it

These prompts are written for the agent, not for you. Paste one into any agent
that can run shell commands: OpenCode, Claude Code, Codex, Gemini CLI, or a
similar tool. The agent reads `SKILL.md` from the repository, installs, checks
its own work, and reports back.

Pick one block and change nothing in it. The default install folder is used, so
there is no path to fill in.

### Install the agent voice only

Use this when you want the agent to talk and you do not want a keyboard
shortcut.

```text
Set up voice-for-agent for me, agent voice only.

Repository: https://github.com/rishb0/voice-for-agent.git

1. Read SKILL.md in that repository first and follow it.
2. Set TARGET to ${XDG_DATA_HOME:-$HOME/.local/share}/voice-for-agent. Clone
   the repository there if it is not there yet, then run bash install.sh from
   that folder.
3. Do not install the double-tap Ctrl hotkey in this run. I only want the
   agent to be able to speak.
4. Never use sudo. If a system package is missing, stop, show me the exact
   command, and wait for me to run it.
5. Register the MCP server for all projects, with absolute paths:
   opencode mcp add voice-for-agent --global -- \
     "$TARGET/.venv/bin/python" "$TARGET/mcp_server.py"
   If I am not using OpenCode, register the same command the way my client
   expects.
6. Add the speaking rules from AGENTS.md to my global agent instructions.
   Stay silent by default: speak only when I say speak, read aloud, say it, or
   voice on.
7. Run bash menu.sh status core and tell me in three lines: is CORE ready, which
   piper voice is installed, and that I need a new session before the tools
   appear.
```

### Install the agent voice and the hotkey

Use this when you also want to select text anywhere and tap Ctrl twice.

```text
Set up voice-for-agent for me with both parts: agent voice, so you can read
short summaries aloud in chat, and the desktop hotkey, so a double-tap of Ctrl
speaks any text I select in any app.

Repository: https://github.com/rishb0/voice-for-agent.git

1. Read SKILL.md in that repository first and follow it.
2. Set TARGET to ${XDG_DATA_HOME:-$HOME/.local/share}/voice-for-agent. Clone
   the repository there if it is not there yet, then run
   bash install.sh --with-service from that folder.
3. Never use sudo. If the input group or a system package is missing, stop,
   show me the exact command, and wait for me to run it. Then tell me that I
   must log out and back in before Ctrl Ctrl can work.
4. Check for wl-clipboard on Wayland or xclip on X11, and show me the apt line
   if neither is installed.
5. Register the MCP server for all projects, with absolute paths:
   opencode mcp add voice-for-agent --global -- \
     "$TARGET/.venv/bin/python" "$TARGET/mcp_server.py"
6. Add the speaking rules from AGENTS.md to my global agent instructions.
   Stay silent by default: speak only when I say speak, read aloud, say it, or
   voice on.
7. Run bash menu.sh status and report the CORE and DESKTOP verdicts
   separately, then tell me to open a new session for the tools.
```

### Add the hotkey to an existing install

Use this when the agent already speaks and you want the keyboard shortcut.

```text
Add the double-tap Ctrl hotkey to my existing voice-for-agent install.

The install is at ${XDG_DATA_HOME:-$HOME/.local/share}/voice-for-agent. Read
SKILL.md there first and follow the hotkey section.

1. Run bash menu.sh service install from that folder.
2. Never use sudo. If the input group is missing, show me the exact command
   and tell me I must log out and back in before the hotkey can work.
3. Check for wl-clipboard on Wayland or xclip on X11 and show me the apt line
   if neither is installed.
4. Run bash menu.sh status desktop and report the result in two lines.
```

### Check what I have

Use this when something is silent, or when you are not sure which part is
installed.

```text
Check my voice-for-agent install and tell me what I have.

The install is at ${XDG_DATA_HOME:-$HOME/.local/share}/voice-for-agent. If it
is not there, say so and stop.

1. Run bash menu.sh status and report the CORE and DESKTOP verdicts
   separately, as they are printed.
2. Run bash menu.sh test and report only the failing items.
3. Prove audio output with: bash menu.sh speak "Voice check passed."
4. Fix what is broken without sudo. If a sudo command is required, show it to
   me and wait.
```

### Remove only the hotkey

Use this to keep agent speech and drop the keyboard shortcut.

```text
Remove only the double-tap Ctrl hotkey from voice-for-agent.

The install is at ${XDG_DATA_HOME:-$HOME/.local/share}/voice-for-agent.

1. Run bash menu.sh service remove from that folder.
2. Do not uninstall the agent voice. Keep .venv, voices, config.json, and the
   MCP registration.
3. Run bash menu.sh status and confirm that CORE is still ready.
```

## Install the agent voice

Every option here installs the shared engine and stops. None of them touches
the hotkey, and none of them needs `sudo`.

### Option 1: clone and install

```bash
git clone https://github.com/rishb0/voice-for-agent.git
cd voice-for-agent
bash install.sh
```

### Option 2: install into a stable data folder

This is the folder the prompts above assume.

```bash
TARGET="${XDG_DATA_HOME:-$HOME/.local/share}/voice-for-agent"

if [ -d "$TARGET/.git" ]; then
  git -C "$TARGET" pull --ff-only
else
  git clone --depth 1 https://github.com/rishb0/voice-for-agent.git "$TARGET"
fi

cd "$TARGET"
bash install.sh
```

### Option 3: one-command bootstrap

```bash
bash bootstrap.sh \
  --repo https://github.com/rishb0/voice-for-agent.git \
  --register-opencode
```

Drop `--register-opencode` if you use a different client. Add `--with-service`
only if you also want the hotkey; see [Add the desktop
hotkey](#add-the-desktop-hotkey).

### What `install.sh` does

1. Finds a supported Python 3.10-3.13 and checks `python3-venv`.
2. Checks for an audio player: `mpv`, `ffplay`, `paplay`, or `aplay`.
3. Creates a local `.venv/` if needed.
4. Installs the pinned packages from `requirements.txt` into `.venv/`.
5. Reads `piper_voice` from `config.json` if present; otherwise uses
   `en_US-ljspeech-high`.
6. Downloads the piper `.onnx` model and `.onnx.json` config into `voices/`.
7. Runs the smoke tests.
8. With `--with-service`, installs and enables the hotkey user service.
9. Prints which parts are now installed and exits non-zero if a required step
   fails.

It is idempotent: running it again repairs the install. It does not run `sudo`,
install system packages, or change the system Python.

If `python3-venv` or an audio player is missing, install it and rerun:

```bash
sudo apt update && sudo apt install -y python3 python3-venv mpv ffmpeg
```

### Register the MCP server

The agent needs one registration to see the tools. OpenCode, for all projects,
from the install folder:

```bash
TARGET="${XDG_DATA_HOME:-$HOME/.local/share}/voice-for-agent"
opencode mcp add voice-for-agent --global -- \
  "$TARGET/.venv/bin/python" "$TARGET/mcp_server.py"
```

Other clients are covered in [MCP server](#mcp-server). Without a registration
the engine still works from the CLI; only the in-chat tools are missing.

## What is installed?

One command answers that, and it answers for each part separately:

```bash
bash menu.sh status
```

A core-only install looks like this. This is a healthy result:

```text
CORE (agent voice)
PASS: virtualenv Python 3.11.15
PASS: Python packages
PASS: piper voice: en_US-ljspeech-high
PASS: audio player: mpv
PASS: config.json
PASS: MCP server imports
INFO: MCP registered for: opencode (all projects)
INFO: speech: idle
CORE: ready

DESKTOP (double-tap Ctrl)
INFO: service: not installed
      add it with: bash menu.sh service install
DESKTOP: not installed

STATUS: core ready, desktop hotkey not installed
```

Read the verdicts, not the individual lines:

| Verdict | Meaning |
|---|---|
| `CORE: ready` | the agent and the CLI can speak |
| `CORE: needs attention` | a required piece is missing; the `FAIL` lines name it |
| `DESKTOP: not installed` | no hotkey. Normal after a plain install, not an error |
| `DESKTOP: needs attention` | the hotkey is installed but cannot work yet; fix the `FAIL` lines |
| `DESKTOP: ready` | double-tap Ctrl works |

There are four common states:

| State | `CORE` | `DESKTOP` |
|---|---|---|
| Nothing installed yet | `needs attention` | `not installed` |
| Agent voice only, the normal case | `ready` | `not installed` |
| Hotkey added, not yet in the `input` group | `ready` | `needs attention` |
| Everything working | `ready` | `ready` |

Check one part only, which is what the prompts use:

```bash
bash menu.sh status core
bash menu.sh status desktop
```

The exit code follows the part you asked about. `status` and `status core` fail
only for core problems, because a missing or broken hotkey must not fail a
working core-only setup. `status desktop` fails when the hotkey is installed and
broken.

Two more checks are worth knowing:

```bash
bash menu.sh speaking    # speaking or idle
bash menu.sh test        # full smoke test
```

## Speak from the command line

This works without the agent and without the hotkey. It needs only the shared
engine, so it is the fastest way to check that audio output works.

```bash
bash menu.sh speak "Deployment finished. Two tests failed."   # wait until done
bash menu.sh async "Deployment finished."                     # return immediately
bash menu.sh stop                                             # stop and clear queue
bash menu.sh speaking                                         # is it talking?
bash menu.sh log                                              # recent activity
```

Directly, without the wrapper:

```bash
./.venv/bin/python speak.py "Deployment finished."
./.venv/bin/python speak.py --async "Deployment finished."
./.venv/bin/python speak.py stop
```

Read from a file or stdin:

```bash
./.venv/bin/python speak.py --file notes.md
./.venv/bin/python speak.py --file - < notes.md
cat notes.md | ./.venv/bin/python speak.py
```

Speak text you selected or copied, without sending a chat message:

```bash
bash menu.sh speak-selection     # highlight text, then run this
bash menu.sh speak-clipboard     # copy text, then run this
bash menu.sh toggle              # stop if speaking, else speak selection
```

`speak-selection` reads the primary selection and falls back to the clipboard.
Some apps, especially terminal UIs, copy the selection to the clipboard instead
of the primary selection; in that case the clipboard is used automatically.

On Wayland, install `wl-clipboard` so selections from native Wayland apps are
readable:

```bash
sudo apt install -y wl-clipboard
```

If the hotkey keeps speaking old text, force one source in `config.json`:

```json
{ "selection_source": "clipboard" }
```

## Add the desktop hotkey

This part is optional. It is the only part that lives outside the install
folder, and the only part that needs `sudo`. It requires the agent voice to be
installed first, because it calls the same engine.

What it adds: select text in any app, tap `Ctrl` twice, and hear it. Tap twice
again while speaking to stop.

Install it once:

```bash
bash menu.sh service install
```

Or install the agent voice and the hotkey in one run:

```bash
bash install.sh --with-service
```

This is a small background service that reads Ctrl presses from `/dev/input`.
It does not use GNOME custom shortcuts, which are unreliable on Wayland.

Use it:

- tap `Ctrl` twice quickly → speak the selection, or the clipboard if nothing is
  selected;
- tap `Ctrl` twice again while speaking → stop.

The service starts at login and runs for your whole desktop session. It never
stores keystrokes. It only measures Ctrl press and release timing, and it ignores
any tap where another key was pressed while Ctrl was held, so `Ctrl+C`,
`Ctrl+V`, and `Ctrl+Z` never trigger it.

Reading `/dev/input` requires the `input` group:

```bash
sudo usermod -aG input "$USER"
```

Log out and back in afterwards, then check:

```bash
id -nG | tr ' ' '\n' | grep -x input
```

Until you do that, `bash menu.sh status` reports `DESKTOP: needs attention`.
That is the expected state after installing the hotkey, not a broken install.

To remove only the hotkey and keep agent speech:

```bash
bash menu.sh service remove
```

## Using the service with systemctl

The service is a normal **systemd user unit** named
`voice-for-agent-hotkey.service`. After installing it once, control it directly
with `systemctl`. You do not need `menu.sh` for daily use.

```bash
# state
systemctl --user status voice-for-agent-hotkey.service

# start and stop on demand
systemctl --user start voice-for-agent-hotkey.service
systemctl --user stop voice-for-agent-hotkey.service

# apply a change
systemctl --user restart voice-for-agent-hotkey.service

# login behaviour
systemctl --user enable voice-for-agent-hotkey.service     # start at login
systemctl --user disable voice-for-agent-hotkey.service    # do not start at login

# logs
journalctl --user -u voice-for-agent-hotkey.service -n 50 --no-pager
journalctl --user -u voice-for-agent-hotkey.service -f
```

Short forms work too:

```bash
systemctl --user restart voice-for-agent-hotkey
journalctl --user -u voice-for-agent-hotkey -f
```

### Notifications

The service shows one desktop notification when it starts. It does not notify
when it stops, because a "stopped" notice would also fire on every failed
restart and turn a crash loop into a stream of notifications.
Speaking shows no notification at all.

If the service cannot start, it retries five times in a minute and then gives
up instead of looping forever. Run `bash menu.sh status` to see whether the
installed unit still points at this folder.

The only other notifications are errors, such as "nothing selected or copied",
because otherwise the hotkey looks broken when there is nothing to read.

### Where the unit lives

```text
${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user/voice-for-agent-hotkey.service
```

It is generated from `systemd/voice-for-agent-hotkey.service.in` so the unit
points at your install folder and a system Python. Reinstalling regenerates it:

```bash
bash menu.sh service install     # render unit, reload, enable, start
```

### Remove the service

```bash
bash menu.sh service remove
```

That stops it, disables it, deletes the unit, and reloads systemd. `bash
uninstall.sh` does the same as part of a full removal.

### `menu.sh` service wrappers

These are thin wrappers around `systemctl` if you prefer them:

```bash
bash menu.sh service install    # same as hotkey install
bash menu.sh service start
bash menu.sh service stop
bash menu.sh service restart
bash menu.sh service status
bash menu.sh service enable
bash menu.sh service disable
bash menu.sh service logs       # journal for the unit
bash menu.sh service remove
```

Run the daemon in the foreground for debugging:

```bash
bash menu.sh hotkey run
```

## Voices

The default configuration speaks Hinglish and English with Indian voices, and
picks the voice from the script of each chunk:

| Text | Voice | Notes |
|---|---|---|
| Latin script, e.g. `Bhai ye kaam ho gaya` | `en-IN-PrabhatNeural` | Indian English male, reads Hinglish naturally |
| Devanagari, e.g. `नमस्ते, काम हो गया` | `hi-IN-MadhurNeural` | Hindi male |

Mixed text that contains Devanagari uses the Hindi voice. `auto_voice` in
`config.json` controls this. Passing `--voice` explicitly turns auto-selection
off for that call.

```bash
./.venv/bin/python speak.py --voice en-IN-PrabhatNeural "Bhai, test pass ho gaya."
./.venv/bin/python speak.py --voice-hi hi-IN-MadhurNeural "नमस्ते, सब ठीक है।"
./.venv/bin/python speak.py --no-auto-voice "Force the main voice."
```

These are synthetic neural voices. They are not a clone of any real person.

### List available voices

```bash
./.venv/bin/python speak.py --list-voices
bash menu.sh voices
```

This lists edge-tts voices when online and every installed piper model in
`voices/`. The default piper voice is marked `default`.

Useful edge-tts voices:

| Voice | Language | Gender |
|---|---|---|
| `en-IN-PrabhatNeural` | Indian English | male |
| `en-IN-NeerjaNeural` | Indian English | female |
| `hi-IN-MadhurNeural` | Hindi | male |
| `hi-IN-SwaraNeural` | Hindi | female |
| `en-US-AriaNeural` | US English | female |

### Change the voice

Edit `config.json`:

```bash
bash menu.sh config edit
```

Then speak again. No reinstall is needed; every new job reads the config.

## Configuration

Create `config.json` from the example:

```bash
cp config.example.json config.json
```

```json
{
  "engine": "edge",
  "voice": "en-IN-PrabhatNeural",
  "voice_hi": "hi-IN-MadhurNeural",
  "auto_voice": true,
  "selection_source": "auto",
  "piper_voice": "en_US-ljspeech-high",
  "rate": "-5%",
  "pitch": "-8Hz",
  "max_spoken_chars": 1200
}
```

| Key | Type | Meaning |
|---|---|---|
| `engine` | `edge` or `piper` | `edge` is online and natural; `piper` is offline. |
| `voice` | string | edge-tts voice for Latin-script text. |
| `voice_hi` | string | edge-tts voice for Devanagari text. |
| `auto_voice` | boolean | Pick `voice_hi` automatically for Devanagari. |
| `selection_source` | string | `auto`, `primary`, or `clipboard` for the hotkey. |
| `piper_voice` | string | Installed piper model name, without `.onnx`. |
| `rate` | string | `+10%`, `-5%`, or `0%`. |
| `pitch` | string | `+10Hz`, `-8Hz`, or `0Hz`. |
| `max_spoken_chars` | number | Spoken character limit before "the rest is on screen". |

Precedence is: command-line option, then `config.json`, then built-in defaults.
`config.json` is ignored by git, so your local voice and tone stay private.

`piper_voice` is the stem of an `.onnx` file in `voices/`. The installer reads
this value and downloads that voice if it is missing. To add a voice later:

```bash
./.venv/bin/python -m piper.download_voices en_US-ljspeech-high --data-dir voices
```

Check the voice's `MODEL_CARD` before using it commercially. Several Piper
voices have non-commercial or research-only terms.

## CLI reference

### Speak text

```bash
./.venv/bin/python speak.py "Deployment finished. Two tests failed."
```

The default engine is `edge`. If edge-tts fails, for example with no network,
the tool logs one line and falls back to piper automatically.

### Clean text without speaking

```bash
./.venv/bin/python speak.py --clean-only --file notes.md
```

The cleaner removes fenced code blocks, markdown marks, URLs, file paths,
hashes, tables, emoji, and ANSI escapes. It keeps the readable words.

### Synthesize to a file instead of playing

```bash
./.venv/bin/python speak.py --engine edge --output speech.mp3 "Hello."
./.venv/bin/python speak.py --engine piper --output speech.wav "Hello."
```

The output container follows the engine: edge writes MP3, piper writes WAV. If
you pass a different extension it is corrected, and the actual path is printed.
If edge-tts falls back to piper, the actual `.wav` path is printed.

### Choose an engine, voice, rate, or pitch

```bash
./.venv/bin/python speak.py --engine piper --piper-voice en_US-ljspeech-high "Offline speech."
./.venv/bin/python speak.py --engine edge --voice en-IN-PrabhatNeural --rate +10% "Faster speech."
./.venv/bin/python speak.py --rate -5% "Slower speech."
./.venv/bin/python speak.py --pitch -8Hz "Deeper speech."
```

### Options

| Option | Meaning |
|---|---|
| `TEXT...` | Text to speak. |
| `--file PATH` | Read text from a file. Use `-` for stdin. |
| `--async` | Queue speech and return immediately. |
| `--engine {edge,piper}` | Force one synthesis engine. |
| `--voice NAME` | edge-tts voice for Latin-script text. |
| `--voice-hi NAME` | edge-tts voice for Devanagari text. |
| `--auto-voice` / `--no-auto-voice` | Pick the Hindi voice automatically for Devanagari. |
| `--piper-voice NAME` | Installed piper voice name (file stem). |
| `--rate +10%` | Speech rate adjustment. |
| `--pitch -8Hz` | Speech pitch adjustment in hertz. |
| `--max-chars N` | Maximum characters spoken before "the rest is on screen". |
| `--output PATH` | Synthesize to a file instead of playing. |
| `--clean-only` | Print cleaned text and exit. |
| `--list-voices` | List edge-tts and installed piper voices. |
| `--is-speaking` | Print `speaking` or `idle`. |
| `stop` | Stop current speech and invalidate every queued job. |

Negative values are accepted as separate arguments: `--rate -5%`, `--pitch -8Hz`.

## MCP server

The MCP server exposes two tools:

- `speak(text)` — queue a short spoken summary and return `"queued"` immediately.
- `stop_speaking()` — stop current speech and clear every queued job.

The server speaks with the same `config.json` as the CLI. It uses stdio, so it
does not open a network port.

### OpenCode

Register for all projects, with absolute paths:

```bash
TARGET="${XDG_DATA_HOME:-$HOME/.local/share}/voice-for-agent"
opencode mcp add voice-for-agent --global -- \
  "$TARGET/.venv/bin/python" "$TARGET/mcp_server.py"
```

Drop `--global` to register only for the project you are in. Registration does
not change any file inside the install folder.

Or use the manual V2 configuration in `examples/opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "voice-for-agent": {
        "type": "local",
        "command": [
          "/ABSOLUTE/PATH/TO/voice-for-agent/.venv/bin/python",
          "/ABSOLUTE/PATH/TO/voice-for-agent/mcp_server.py"
        ],
        "codemode": false
      }
    }
  }
}
```

### Claude Code

```bash
TARGET="${XDG_DATA_HOME:-$HOME/.local/share}/voice-for-agent"
claude mcp add --scope user voice-for-agent -- \
  "$TARGET/.venv/bin/python" "$TARGET/mcp_server.py"
```

The same command is in `examples/claude-code.sh`.

### Gemini CLI

Use the `mcpServers` block in `examples/gemini-settings.json`. Replace
`/ABSOLUTE/PATH/TO/voice-for-agent` with this folder's absolute path.

### Tool names

The server name is `voice-for-agent`. Some clients prefix tool names, so the
tools may appear as `voice-for-agent_speak` and
`voice-for-agent_stop_speaking`. The underlying names are `speak` and
`stop_speaking`.

## Agent rules and skill

| File | Purpose |
|---|---|
| `AGENTS.md` | Pasteable rules: when and how the agent should speak. |
| `AGENT_GUIDE.md` | Operations guide: install, service, status, tests, config, safety. |
| `SKILL.md` | Portable skill entry point for any agent given this repository URL. |
| `.opencode/skills/voice-for-agent/SKILL.md` | OpenCode-discoverable skill. |

`AGENTS.md` tells the agent to:

- stay silent by default;
- speak when the user says "speak", "read aloud", "say it", or "voice this";
- speak after every answer only after the user says "voice on";
- keep the spoken summary to 2–4 plain sentences;
- avoid reading code, commands, paths, or long lists aloud;
- call `stop_speaking` when the user says "stop talking", "mute", or
  "voice off".

The full answer stays on screen. Only the short summary is spoken. Check the
current audio state with `bash menu.sh speaking`.

## Update

```bash
cd /path/to/voice-for-agent
git pull --ff-only
bash install.sh
bash menu.sh service install     # only if the unit or service changed
bash menu.sh status
```

With the bootstrap install folder:

```bash
cd "${XDG_DATA_HOME:-$HOME/.local/share}/voice-for-agent"
git pull --ff-only
bash install.sh
```

`config.json`, `voices/`, and `.run/` are untouched by `git pull`.

## Uninstall

The two parts are removed separately.

Remove only the desktop hotkey and keep agent speech. This keeps `.venv/`,
`voices/`, `config.json`, and the MCP registration:

```bash
bash menu.sh service remove
```

Remove everything, including the hotkey unit:

Preview what will be removed:

```bash
bash uninstall.sh --dry-run
```

Remove with a confirmation prompt:

```bash
bash uninstall.sh
```

Remove without prompting, for an agent after the user confirms:

```bash
bash uninstall.sh --yes
```

Keep downloaded voices and local config:

```bash
bash uninstall.sh --yes --keep-voices --keep-config
```

`uninstall.sh` removes:

- `.venv/`
- `voices/` (unless `--keep-voices`)
- `.run/`
- `.tmp/`
- `config.json` (unless `--keep-config`)
- `__pycache__/` and `*.pyc`
- the `voice-for-agent-hotkey.service` user unit, if installed

It never removes source files, documentation, examples, tests, `LICENSE`, or
`THIRD_PARTY_NOTICES.md`.

After a full uninstall, remove the MCP registration from your agent client, and
optionally leave the `input` group:

```bash
sudo gpasswd -d "$USER" input
```

## Files and layout

| Path | What it is |
|---|---|
| `menu.sh` | Single entry point: interactive menu and all commands. |
| `speak.py` | CLI, text cleaner, chunker, synthesis, playback, queue, stop. |
| `mcp_server.py` | Thin FastMCP stdio wrapper exposing `speak` and `stop_speaking`. |
| `hotkey.py` | Double-tap Ctrl daemon that reads `/dev/input`. |
| `systemd/voice-for-agent-hotkey.service.in` | Unit template, rendered on install. |
| `install.sh` | Idempotent setup and self-test. Never uses `sudo`. |
| `uninstall.sh` | Removes generated files, config, voices, and the user unit. |
| `bootstrap.sh` | Clone or update from a Git URL, install, optionally register OpenCode. |
| `requirements.txt` | Pinned Python dependencies. |
| `config.example.json` | Example local configuration. |
| `AGENTS.md` | Pasteable speaking rules for agents. |
| `AGENT_GUIDE.md` | Operations guide for agents. |
| `SKILL.md` | Portable agent-skill entry point. |
| `.opencode/skills/voice-for-agent/SKILL.md` | OpenCode-discoverable skill. |
| `examples/` | Registration snippets for OpenCode, Claude Code, Gemini CLI. |
| `tests/smoke_test.sh` | End-to-end tests. |
| `tests/test_hotkey.py` | Double-tap Ctrl detector unit tests. |
| `tests/test_voice.py` | Voice selection, rate, and pitch unit tests. |
| `tests/test_selection.sh` | Primary selection vs clipboard decision tests. |
| `.github/workflows/ci.yml` | CI: syntax checks and unit tests. |
| `LICENSE` | MIT License for this project. |
| `THIRD_PARTY_NOTICES.md` | Dependency and voice-model license notes. |
| `.venv/`, `voices/*.onnx`, `.run/`, `.tmp/` | Generated locally, ignored by git. |

Everything persistent stays inside the install folder, except the optional user
unit in `~/.config/systemd/user/`.

| Path | Approximate size | Purpose |
|---|---:|---|
| `.venv/` | about 270 MB | Local Python environment and packages. |
| `voices/` | 109 MB for the default voice | Downloaded piper model and config. |
| `.run/` | small | Locks, generation counter, log. |
| `.tmp/` | small | Temporary audio, deleted after playback. |
| `config.json` | small | Optional local configuration. |

```bash
du -sh .venv voices .run .tmp 2>/dev/null
```

Pip caching is disabled with `--no-cache-dir`, so no persistent package cache is
kept in `~/.cache/pip`.

## Tests

```bash
bash menu.sh test
```

or directly:

```bash
bash tests/smoke_test.sh
```

The smoke test checks:

1. edge-tts produces audio (requires network);
2. piper produces audio offline;
3. the text cleaner removes markdown, URLs, code, paths, hashes, tables, emoji;
4. the MCP server starts and lists `speak` and `stop_speaking`;
5. real playback works, or an audio-file fallback passes with no audio device;
6. the double-tap Ctrl detector unit tests;
7. voice selection, rate, and pitch unit tests;
8. primary selection vs clipboard decision tests.

`install.sh` runs the same suite at the end.

## Troubleshooting

Start with the verdicts, then read only the section for the part that failed:

```bash
bash menu.sh status
bash menu.sh log
```

If you installed the agent voice only, you can skip the desktop hotkey section.

### Speech problems

**`edge-tts failed, falling back to piper`** — edge-tts needs network access.
Piper still works offline. To force local speech, use `--engine piper`.

**`piper voice model missing`** — the selected `piper_voice` is not installed.
Run `bash install.sh`, or download it with
`./.venv/bin/python -m piper.download_voices NAME --data-dir voices`.

**`no audio player found`** — install `mpv` or FFmpeg:

```bash
sudo apt update && sudo apt install -y mpv ffmpeg
```

**`playback failed`** — the player exists but cannot reach an audio device.
Check desktop audio, PipeWire/PulseAudio, or WSL audio. Run `ffplay` manually to
see the error.

**No sound but no error** — synthesize a file and play it with your normal player:

```bash
./.venv/bin/python speak.py --engine piper --output test.wav "test"
```

**`nothing to speak`** — the input was empty, or the cleaner removed everything
(code blocks and URLs only). Check with `--clean-only`.

**Wrong language voice** — Devanagari uses `voice_hi`; Latin script uses `voice`.
Set `auto_voice` to `false` to always use `voice`.

### Agent and MCP problems

**MCP client does not show the tools** — use absolute paths to
`.venv/bin/python` and `mcp_server.py`, then run the command manually to see
startup errors. The server must run where `mcp` is installed, which is `.venv/`.

**`install.sh` cannot find a supported Python** — install Python 3.11 or 3.12
and `python3-venv`. Python 3.14 is intentionally rejected by the piper stack.

**A queued job will not stop** — run `./.venv/bin/python speak.py stop`. If a
stale process remains, inspect it with `ps -ef | grep speak.py` before killing
anything.

### Desktop hotkey problems

**`Unit voice-for-agent-hotkey.service could not be found`** — the unit is not
installed. Run `bash menu.sh service install`.

**Service is `active` but double-tap Ctrl does nothing** — check group access and
the log:

```bash
id -nG | tr ' ' '\n' | grep -x input
bash menu.sh log 20
journalctl --user -u voice-for-agent-hotkey.service -n 30 --no-pager
```

The log line `hotkey: watching N input device(s)` means it found keyboards. If it
says `no readable /dev/input devices`, add yourself to the `input` group and log
out and back in.

**Double-tap works, but nothing is spoken** — the selection may be empty. The
daemon falls back to the clipboard. Check that `xclip` or `wl-clipboard` is
installed, and look at `.run/speak.log` for `speak-selection` lines.

**Double-tap speaks old text** — the app put the new selection in the clipboard
while the X11 primary selection stayed stale. Install `wl-clipboard` on Wayland,
or set `"selection_source": "clipboard"` in `config.json`. The log line
`speak-selection: N chars via ... (mode=...)` shows which source was used.

**Service dies after a crash** — `Restart=on-failure` with `RestartSec=5` brings
it back automatically. Confirm with `systemctl --user status`.

**Service does not start at login** — enable it:

```bash
systemctl --user enable voice-for-agent-hotkey.service
```

## Platform support

- **Linux:** supported.
- **WSL:** supported; audio depends on the WSL audio setup. systemd user services
  need systemd enabled in WSL.
- **macOS:** not supported by the current installer or player list. The Python
  code uses Unix features, but `install.sh` is Debian/apt-specific and there is
  no `afplay` support yet.
- **Native Windows:** not supported. `speak.py` uses `fcntl` and Unix process
  groups for queueing and stop. Use WSL instead.

## Privacy and security

- **edge-tts sends the text to Microsoft.** Do not send secrets or private data
  through the edge engine.
- **piper runs locally.** Use `--engine piper` when the text must stay on the
  machine.
- There are no API keys, accounts, telemetry, or network listeners.
- The MCP server uses stdio only.
- The hotkey service reads `/dev/input` but stores no keystrokes. It keeps only
  Ctrl press and release timing in memory and never writes key data to disk.
- Text is passed to subprocesses as argument lists, not through a shell.
- `--file` reads any path the current user can read; treat it like any other
  file-reading CLI.
- Async errors go to `.run/speak.log`. Temporary audio is deleted after each
  chunk and by `stop`.

## Limits

- Output only: no microphone, no speech-to-text, no realtime duplex chat.
- edge-tts needs internet; piper is offline but less expressive.
- Long text is truncated for speech, not summarized. The agent's full answer
  stays on screen.
- Speech is serialized. A second job waits for the first unless you call `stop`.
- One piper voice is installed by default. Add more with the download command.
- The hotkey service needs `systemd` user units and `input` group access.
- No native Windows or macOS installer is included. WSL/Linux is the tested path.

## Voice models and licensing

The default piper voice is `en_US-ljspeech-high`:

- trained from scratch on the LJ Speech dataset;
- dataset license: public domain;
- model card:
  <https://huggingface.co/rhasspy/piper-voices/raw/main/en/en_US/ljspeech/high/MODEL_CARD>.

The model files are downloaded by `install.sh` and are ignored by git. They are
not part of this repository.

Piper voice licensing is inconsistent. Many English voices are fine-tuned from
the Lessac voice and carry research-only or non-commercial terms. The older
`en_US-lessac-medium` voice, for example, uses the Blizzard 2013 research
license and is not suitable for commercial use. Check the `MODEL_CARD` of any
voice you redistribute or use commercially.

Edge-tts voices are provided by Microsoft under its terms of service.

This project's own code is licensed under the **MIT License**. It uses
third-party dependencies under their own terms: `edge-tts` is LGPL-3.0,
`piper-tts` is GPL-3.0-or-later, and `mcp` and `onnxruntime` are MIT. See
`LICENSE` and `THIRD_PARTY_NOTICES.md`.

If you redistribute a combined package that includes `piper-tts`, follow the
GPL-3.0-or-later terms for that combined distribution.

## Repository hygiene

Generated and private files are ignored by git:

- `.venv/` — local Python environment;
- `voices/*.onnx` and `voices/*.onnx.json` — downloaded voice models;
- `.run/` and `.tmp/` — runtime state and temporary audio;
- `config.json` — local configuration;
- `__pycache__/`, `*.pyc`, audio files, and logs.

Before publishing, run `git status` and confirm none of those appear. The
example registration files use `/ABSOLUTE/PATH/TO/voice-for-agent` placeholders.

## Publish to GitHub

Create an empty **public** repository named `voice-for-agent` on GitHub. From a
fresh copy of this folder:

```bash
git init
git add .
git commit -m "Initial public release"
git branch -M main
git remote add origin https://github.com/rishb0/voice-for-agent.git
git push -u origin main
```

Confirm `git status` does not show `.venv/`, `voices/*.onnx`, `.run/`, `.tmp/`,
or `config.json`.

The documentation uses `rishb0` as the publishing account. If you push to a
different account or organization, replace `rishb0` in `README.md`, `SKILL.md`,
`AGENT_GUIDE.md`, `bootstrap.sh`, and the `.opencode` skill. Set the repository
visibility to public, enable Issues, and add topics such as `text-to-speech`,
`tts`, `mcp`, `opencode`, `piper`, and `edge-tts`.

The GitHub Actions workflow runs syntax checks and the unit tests on every push
and pull request. It does not need network, audio hardware, or the piper voice
model.

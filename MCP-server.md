# The MCP server — let an AI agent drive ZX Next Unite

> **Since 9.7.57.** Settings → **Enable MCP server** starts a
> [Model Context Protocol](https://modelcontextprotocol.io) server on this PC.
> An AI agent — **Claude Code**, **Claude Desktop**, Cursor, any MCP client —
> then gets **tools** for what the app does and can chain them into a workflow:
> *build the game, put it on the card, boot MAME on it*, or *push the build to
> the Next on the desk, verify it, run it*.

Every tool is the same operation a button performs, through the same code, so
an agent can do what you can and nothing more. The server is **off by
default**, binds **127.0.0.1 only** (never reachable from another machine) and
can require a bearer token. Nothing extra to install: it is part of the app.

## Contents

- [Enabling it](#enabling-it)
- [Connecting a client](#connecting-a-client)
- [Getting started: your first session](#getting-started-your-first-session)
- [Two workflows](#two-workflows)
- [Every tool](#every-tool)
- [CSpect's own MCP server](#cspects-own-mcp-server)
- [Options and files](#options-and-files)
- [Security](#security)
- [Troubleshooting](#troubleshooting)

## Enabling it

Settings → **NextSync** section → **Enable MCP server**. The row carries:

| Control | What it does |
|---|---|
| **Enable MCP server** | Starts the server now and at every launch while ticked. |
| **Port** | 2050 by default (2048 is NextSync's, 2222 the RS232 ESP emulation's, 2051 CSpect's MCP server — see below). A running server is restarted on a new port a moment after you stop typing. |
| **Require bearer token** | Every request must carry `Authorization: Bearer <token>` (or the `ZXNEXTUNITE-MCP-TOKEN` header); anything else gets HTTP 401. Ticking it mints a random 64-character token; **Generate** makes a new one; the field is editable. |
| **Connect Claude Code with: …** | The one-line setup for the *current* port and token, selectable, with a **Copy to clipboard** button beside it. |

The NextSync console logs `MCP server listening on http://127.0.0.1:2050/mcp`
when it starts, and every tool call after that (`MCP: next_deploy -> ok (12.4s)`).

## Connecting a client

**Claude Code** talks Streamable HTTP directly — no shim. Paste the command
from Settings (the *Copy to clipboard* button has it) in a terminal:

```bash
claude mcp add --transport http zx-next-unite http://127.0.0.1:2050/mcp
```

With *Require bearer token* on, the copied command already carries
`--header "Authorization: Bearer <token>"`. Check with `claude mcp list`, then
ask Claude Code to *"load C:\images\next.img and list /games"*.

**Claude Desktop** (and any client that can only spawn a process) runs a small
**stdio shim** that relays each request to the app already running. In
`claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "zx-next-unite": {
      "command": "zx-next-unite-mcp",
      "args": ["--port", "2050"]
    }
  }
}
```

`zx-next-unite-mcp` is the console script of a pipx / pip install. A source
checkout uses `"command": "python", "args": ["C:\\path\\zx-next-unite.py", "--mcp-stdio"]`;
the portable Windows build `zx-next-unite.exe --mcp-stdio`. The shim takes
`--url`, `--port`, `--token`, `--timeout`, or the environment variables
`ZX_NEXT_UNITE_MCP_URL`, `ZX_NEXT_UNITE_MCP_PORT`, `ZX_NEXT_UNITE_MCP_TOKEN`.
When the app is not running (or its server is off) every request is answered
with a JSON-RPC error that says so, not a dead pipe.

**Anything else:** `POST` JSON-RPC 2.0 to `http://127.0.0.1:2050/mcp`;
`GET http://127.0.0.1:2050/` prints a help line with the tool names.

## Getting started: your first session

Five minutes from a cold start to an agent driving the app.

### 1. Start the app from this checkout and switch the server on

```bash
python zx-next-unite.py
```

(or the portable `zx-next-unite.exe`, or the `zx-next-unite` command of a pipx
install). On the **Settings** tab tick **Enable MCP server**. The NextSync
console answers:

```
MCP server listening on http://127.0.0.1:2050/mcp
```

The setting persists, so from now on the server starts with the app.

### 2. Register the server with Claude Code

Press **Copy to clipboard** beside the hint line in Settings and paste it in a
terminal — or type it:

```bash
claude mcp add --transport http zx-next-unite http://127.0.0.1:2050/mcp
```

```
Added HTTP MCP server zx-next-unite with URL: http://127.0.0.1:2050/mcp to local config
```

Check it:

```bash
claude mcp list
```

`zx-next-unite: http://127.0.0.1:2050/mcp (HTTP) - ✓ Connected` is what you
want. `✘ Failed to connect` means the app is not running, the toggle is off, or
the port in the command differs from the one in Settings — re-copy the command.

### 3. Open a fresh Claude Code session in this folder

Claude Code discovers a server's tools when a session **starts** (in a session
that is already open, `/mcp` reconnects). The 46 tools appear as
`mcp__zx-next-unite__<name>`, and Claude picks them from plain requests — you
never type a tool name unless you want to.

### 4. Try these prompts

| You type | What runs |
|---|---|
| *What is ZX Next Unite doing right now?* | `app_status` |
| *Load C:\temp\cspect-next-2gb.img and list /games* | `image_load`, `image_ls` |
| *Put C:\projects\mygame\mygame.nex into /games on the image and start MAME with it* | `image_put`, then `emulator_start` with `file` and `image_dir` |
| *Start CSpect on the image with its own MCP server on port 2051* | `emulator_start emulator=CSpect cspect_mcp=true` |
| *Start the NextSync listener with sync root C:\temp\sync and tell me when a Next connects* | `nextsync_listener_start`, then `next_sessions` |
| *Deploy C:\projects\mygame\mygame.nex to the Next and run it* | `next_deploy` — upload, CRC-32 verify on the Next, leave listen mode; with `autoexec.bas` on the card the Next runs it |
| *Show the last 20 lines of the NextSync console* | `app_log_tail console=nextsync lines=20` |
| *Stop the emulator you started* | `emulator_processes`, `emulator_stop` |

To name a tool directly: *call the app_status tool of zx-next-unite*.

### 5. A build-and-run loop, as one prompt

> Build my game with its build.ps1, then put the .nex on the loaded image under
> /games and start MAME with it; if MAME refuses, tell me why.

Claude runs the build, then `image_put`, then `emulator_start`; on a refusal it
reads the reason from the result (no image loaded, the image held by a running
emulator, the file missing) and tells you. Swap the last step for *deploy it to
the Next and run it* and the same loop lands the build on real hardware through
`next_deploy`.

### 6. What you see in the app meanwhile

Every call is a line on the NextSync console — `MCP: image_put -> ok (0.1s)`,
`MCP: next_ls -> refused (0.0s): no Next is seated on the listener…` — and in
the file log. A refusal always comes back to the agent as readable text, so you
can simply ask Claude what went wrong.

## Two workflows

### Deploy to the Next on the desk

The [push-to-hardware](https://github.com/jclauzel/ZX-Next-Unite/blob/main/extra/README.md#push-to-hardware-from-vs-code-send-tonextps1--autoexec)
loop of `extra/Send-ToNext.ps1`, in one tool call. Install
`extra/autoexec.bas` in `/nextzxos` on the card once: it boots the Next into
`.sync5 -L` (or ZX Next Remote's Listener) and runs whatever lands at
`/home/incoming.nex`. Then the agent:

1. `nextsync_listener_start` (optionally `sync_root=…`) — the Next dials in,
   `next_sessions` lists it;
2. `next_deploy local_path=build/game.nex` — upload, **CRC-32 verify on the
   Next**, then leave listen mode; the loop soft-resets and `.nexload`s it.
   A build that does not verify is never run.

### Deploy to an emulator

`image_load` (or `image_download_nextzxos`), then
`emulator_start emulator=MAME file=build/game.nex image_dir=/home`: the file is
put into the image, MAME boots the card and NextZXOS is typed the `.nexload`
command. For CSpect: `emulator_start emulator=CSpect file=build/game.nex`.
`emulator_processes` / `emulator_stop` end the run afterwards.

## Every tool

46 tools, six families. A `?` marks an optional argument; every `next_*` tool
also takes `session` (a sid from `next_sessions`) to target one seated Next —
without it, the active one answers. A refused operation (no image loaded, no
Next seated, hdfmonkey said no, the bytes on the Next differ) comes back as an
`isError` result carrying the reason, so the agent reads it and tries
something else.

### App

| Tool | Arguments | What it does |
|---|---|---|
| `app_status` | — | What ZX Next Unite is doing right now: version, data folder, the loaded disk image and its usage, the tools found (hdfmonkey, CSpect, MAME), the emulators started from the app, the RS232 ESP emulation, the NextSync listener / classic server / HTTP bridge and the Nexts seated on the listener. |
| `app_log_tail` | `console`? (`sdcard` / `nextsync` / `file`), `lines`? (default `50`) | The last lines of one of the app's consoles: 'sdcard' (the SD Card Utility log: hdfmonkey, emulator launches, downloads), 'nextsync' (the NextSync console: listener, transfers, protocol diagnostics) or 'file' (the rotating zx-next-unite.log). |

### Disk image (SD Card Utility)

| Tool | Arguments | What it does |
|---|---|---|
| `image_status` | — | The disk image loaded on the SD Card tab: path, whether it exists, FAT usage (used %, free bytes), whether an emulator started from the app holds it, and the write verdict. |
| `image_load` | `path` | Load a NextZXOS SD-card image (.img or .hdf) on the SD Card tab, as 'Select NextZXOS disk Image' does: it becomes the image every image_* tool and emulator_start work on. Waits for the root listing. |
| `image_unload` | — | Unload the disk image from the SD Card tab (clears the image box). |
| `image_recent` | — | The disk images remembered in the SD Card tab's image box (most recent first), with whether each file still exists and the cached write verdict. |
| `image_download_nextzxos` | `size`? (`2gb` / `4gb` / `8gb`), `dest_dir`?, `load`? (default `True`) | Download a stock NextZXOS distribution SD-card image from zxnext.uk (the 'Download NextZXOS Image' button), extract the .img next to the zip and, by default, load it. Hundreds of MB: this can take minutes. |
| `image_ls` | `path`? (default `/`) | List a folder inside the loaded disk image (hdfmonkey ls). |
| `image_get` | `image_path`, `local_path` | Copy one file OUT of the loaded disk image to this PC. |
| `image_put` | `local_path`, `image_dir`? (default `/`) | Copy a local file or a whole folder INTO the loaded disk image (hdfmonkey put; folders are created as needed). Refused while an emulator started from the app holds the image. |
| `image_mkdir` | `path` | Create a folder inside the loaded disk image. |
| `image_rm` | `path`, `recursive`? (default `False`) | Delete a file - or, with recursive=true, a whole folder - inside the loaded disk image. No confirmation, no Recycle Bin. |
| `image_rename` | `old_path`, `new_path` | Rename or move a file or folder inside the loaded disk image. hdfmonkey has no rename: the entry is copied out, written back under the new name, checked, and only then is the original deleted (a folder recursively). |

### Emulators

| Tool | Arguments | What it does |
|---|---|---|
| `emulator_list` | — | The emulators ZX Next Unite found (MAME, CSpect) and whether each can start right now; a non-empty 'blocked' says why not (no image loaded, the image held by a running emulator...). |
| `emulator_start` | `emulator` (`MAME` / `CSpect`), `file`?, `image_dir`?, `cspect_mcp`?, `cspect_mcp_port`? | Start MAME or CSpect on the loaded disk image, as the Launch buttons do. With `file` (a local .nex/.tap/.sna/.z80 ...) the emulator starts that program: CSpect loads it directly; MAME needs it ON the card, so it is put into `image_dir` first (default: the app stages it under /zxnu-start) and NextZXOS is typed the .nexload command. CSpect 4.2.0+ can start its OWN MCP server (`-mcp=<port>`): the Settings toggle decides, `cspect_mcp` / `cspect_mcp_port` override it for this launch, and the answer names the port so you can connect to CSpect's server as well. Returns the process id (see emulator_processes / emulator_stop). |
| `emulator_processes` | — | The emulators started from ZX Next Unite that are still running (pid, emulator, the image they hold). |
| `emulator_stop` | `pid` | Stop an emulator started from ZX Next Unite (its whole process tree), by pid from emulator_processes. |

### RS232 ESP emulation (MAME)

| Tool | Arguments | What it does |
|---|---|---|
| `esp_emulation_status` | — | The RS232 ESP emulation for MAME (the Wi-Fi module an emulated Next talks to): running, port, sessions, the address it reports, how many MAMEs share it, and the Settings toggle. |
| `esp_emulation_start` | `port`?, `verbose`? | Start the RS232 ESP emulation (and turn its Settings toggle on so MAME launches wire to it), optionally on another port. A worker already held by a running MAME keeps its port; the answer says which port is live. |
| `esp_emulation_stop` | `force`? (default `False`) | Stop the RS232 ESP emulation. Refused while a MAME started from the app still uses it, unless force=true (that MAME loses its Wi-Fi). |

### NextSync servers

| Tool | Arguments | What it does |
|---|---|---|
| `nextsync_status` | — | The NextSync side: the Remote Explorer listener (running, port, sync root, the Nexts seated), the classic Sync3/Sync4 server, and the HTTP bridge. |
| `nextsync_listener_start` | `sync_root`? | Start the Remote Explorer's NextSync listener (TCP 2048): a Next running `.sync5 -L` or ZX Next Remote's Listener then dials this PC and is seated for the next_* tools. Optionally sets the sync root first (the local folder the Remote Explorer's left pane shows). The classic server must not be running. |
| `nextsync_listener_stop` | — | Stop the Remote Explorer's NextSync listener: every seated Next is told to leave listen mode (the .sync5 dot returns to BASIC). |
| `nextsync_set_sync_root` | `path` | Set the NextSync sync root: the local folder the classic server sends and the Remote Explorer's left pane shows. Persisted. |
| `nextsync_classic_start` | `mode`? (`once` / `always`) | Start the classic NextSync server (Jari Komppa's protocol, TCP 2048): the Next runs `.sync5` and pulls every changed file under the sync root. 'once' serves one sync and stops; 'always' keeps serving until nextsync_classic_stop. The listener must not be running. Returns at once; the transfer runs in the background. |
| `nextsync_classic_stop` | — | Stop the classic NextSync server. |
| `nextsync_http_bridge_start` | `port`? | Start the NextSync HTTP bridge (Flask; the web routes the Next's .http command, curl and the PowerShell module use), optionally on another port. Not persisted: the Settings toggle is left alone. |
| `nextsync_http_bridge_stop` | — | Stop the NextSync HTTP bridge. |

### The Nexts seated on the listener

| Tool | Arguments | What it does |
|---|---|---|
| `next_sessions` | — | The Nexts seated on the listener: sid, address, friendly name and which one is active (the one next_* tools target by default). |
| `next_select` | `session` | Make a seated Next the active one (the Remote Explorer switches to it); the others idle on. |
| `next_version` | `session`? | Which program answers on a seated Next and its build: type 'sync' (the .sync5 dot), 'httpbridge' / 'n2n' / 'zxnt' (ZX Next Remote flavors), 'qlnextremote' / 'qlnt' (the QL jobs), plus its version number. |
| `next_drives` | `session`? | The drive letters mounted on a seated Next and the current one. |
| `next_free` | `drive`?, `session`? | Free space on a drive of a seated Next (bytes). |
| `next_ls` | `path`? (default `/`), `session`? | List a folder on a seated Next. |
| `next_get` | `remote_path`, `local_dir`, `session`? | Download a file - or a whole folder, recreated intact - from a seated Next into a local folder. |
| `next_put` | `local_path`, `remote_path`, `verify`? (default `True`), `session`? | Upload a local file - or a whole folder, recursively - to a seated Next, verifying each file by the CRC-32 the Next computes of it (or a read-back when the listener predates the crc op). A file whose bytes differ is reported as an error. |
| `next_mkdir` | `path`, `session`? | Create a folder on a seated Next. |
| `next_rmdir` | `path`, `session`? | Remove an EMPTY folder on a seated Next. |
| `next_rm` | `path`, `session`? | Delete a file on a seated Next. |
| `next_rmtree` | `path`, `session`? | Delete a folder and everything in it on a seated Next. No confirmation. |
| `next_rename` | `old_path`, `new_path`, `session`? | Rename or move a file or folder on a seated Next. |
| `next_copy` | `src`, `dst`, `session`? | Copy a file ON a seated Next (also across its drives, e.g. c:/a -> m:/a); ZX Next Remote copies files only, the dot and the QL jobs also folders. |
| `next_size` | `path`, `session`? | Total size of a file or folder tree on a seated Next (the .sync5 dot and the QL jobs answer; ZX Next Remote declines). |
| `next_crc` | `path`, `session`? | CRC-32 of one file computed ON a seated Next (8 hex digits; needs .sync5 5.9.2 / ZX Next Remote 1.0.8 / QLNextRemote 0.1.0). |
| `next_exit` | `session`? | Make a seated Next leave listen mode and exit its program (the .sync5 dot returns to BASIC; ZX Next Remote saves its settings and soft-resets into NextZXOS). With the autoexec loop on the card this is what RUNS a pushed build. The seat is freed. |
| `next_deploy` | `local_path`, `remote_path`? (default `/home/incoming.nex`), `verify`? (default `True`), `run`? (default `True`), `session`? | Push a build to a seated Next and run it - the extra/Send-ToNext.ps1 workflow in one call: upload `local_path` to `remote_path`, verify it (CRC-32 computed on the Next, else a read-back), then make the Next leave listen mode; with extra/autoexec.bas installed in /nextzxos the Next soft-resets, finds the file at /home/incoming.nex and .nexloads it. A build that does not verify is never run. |

Paths on the Next and inside an image use forward slashes: `/games/a.nex`,
`c:/dot`, `m:/`. Local paths are this PC's.

## CSpect's own MCP server

CSpect 4.2.0 and later carries an MCP server behind `-mcp[=port]` (see its
`ReadMe.txt`; in 4.5.0 it is a Patreon-build feature, so the public build opens
no port for it yet). Settings → **Start CSpect with its MCP server** (under the
CSpect launch parameters) makes every CSpect launch add `-mcp=<port>` — 2051 by
default, next to the app's 2050 — and `emulator_start` accepts `cspect_mcp` /
`cspect_mcp_port` to override it for one launch. The answer and
`emulator_processes` name the port, so an agent can register CSpect's server as
a second MCP server and drive the emulator itself (breakpoints, memory, keys)
while driving the app through this one: **two servers, two ports, at the same
time**. A `-mcp` typed into the launch parameters is replaced while the toggle
is on; with it off, a typed one is yours and stays.

## Options and files

| Where | What |
|---|---|
| `hdfg.cfg` | `mcp_server` (true/false), `mcp_port`, `mcp_token_enabled`, `mcp_token`; `cspect_mcp`, `cspect_mcp_port`. |
| Shim | `zx-next-unite-mcp [--url …] [--port N] [--token T] [--timeout S]`, or `ZX_NEXT_UNITE_MCP_URL` / `ZX_NEXT_UNITE_MCP_PORT` / `ZX_NEXT_UNITE_MCP_TOKEN`; `zx-next-unite --mcp-stdio` is the same shim from the app's launcher. |
| Help tab | The **MCP server (AI agents)** section of the built-in Help repeats the setup in the UI's language. |
| Source | `zxnu_mcp.py` (dispatcher, transport, shim, tools — stdlib only), `zxnu_mcp_ops.py` (the app side), [docs/MCP_SERVER.md](https://github.com/jclauzel/ZX-Next-Unite/blob/main/docs/MCP_SERVER.md), `tests/test_mcp_server.py`. |

## Security

- Loopback only; never reachable from another machine.
- A browser page cannot reach it: an `Origin` header that is not loopback is
  refused (403).
- The optional bearer token is compared in constant time; like the HTTP
  bridge's, it is stored in `hdfg.cfg` in plain text.
- What an agent can do is what **you** can do from the app on this PC: it
  reads and writes local files you name, writes into the loaded image, and
  moves files to and from the Nexts seated on the listener. `image_rm`,
  `next_rm` and `next_rmtree` ask no confirmation.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Claude Code says the server failed to connect | The app is not running, or **Enable MCP server** is off, or the port differs from the one in the command — re-copy the command from Settings. |
| `MCP server not started: port 2050 is already in use` | Another program holds the port: change **Port** (the server restarts a moment later) and re-copy the command. |
| Every tool answers HTTP 401 | **Require bearer token** is on and the client's token is stale — re-copy the command, or untick it. |
| `next_*` tools say *the NextSync listener is not running* | Call `nextsync_listener_start` first (a sync root is needed; pass `sync_root=`). |
| `next_*` tools say *no Next is seated* | The listener is up but no Next has dialed in: run `.sync5 -L` (or ZX Next Remote's Listener) on the Next, pointed at this PC. |
| `image_*` tools say *no disk image is loaded* | `image_load` (or `image_download_nextzxos`) first. |
| `image_put` is refused | An emulator started from the app holds the image — `emulator_stop` it, or wait for it to exit. |
| A tool waits and then says *the app's window did not answer* | A modal dialog is open in the app (a confirm, a file picker); close it and retry. |

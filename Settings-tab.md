# The Settings tab 🔩

> **In one line:** every option in the app, on one scrolling page, saved
> instantly to `hdfg.cfg`.

There is no OK or Apply button — changes take effect and are written as you make
them. Everything lives in a single file, **`hdfg.cfg`**, next to the app. If you
ever want to start clean, back that file up and delete it; the app recreates it
with defaults on the next launch.

The **Open config file** button at the bottom (**Advanced** mode) opens it in
your text editor.

This page groups the settings by subject and covers both modes.

![The Settings tab](images/settings-tab.png)

*The page in **Basic** mode, which shows the settings most people need. Flip the
switch at the top right to **Advanced** for all of them.*

## Basic and Advanced mode

Since 9.7.63 the tab opens in **Basic** mode, with only the settings most people
need. **If a setting described on this page is missing from yours, flip the
switch at the top right to Advanced.** The app remembers your choice.

The switch only changes what you *see*. A setting you changed in Advanced mode
keeps its value, and keeps working, when you go back to Basic.

| Subject | Shown in Basic mode | Advanced adds |
|---|---|---|
| **General** | The app's own update check, application language, Wizzy, desktop theme, general and Retro log font sizes | Colours, background image and its opacity, the ZX Next Remote update check |
| **Files** | Send deleted files to the Recycle Bin | The nearly-full warning, deleting without confirmation |
| **Online catalogues** | Search sort order, show the itch.io tab | Searching all catalogues together, autocompletion, everything about the gallery layout |
| **NextSync** | Start the Remote Explorer server on startup, verify the CRC of sent files, the HTTP bridge | What to do when a sent file already exists, the bridge's bearer token, the **Legacy NextSync** tab |
| **MCP server** | On / off, port, the line that connects Claude Code | Its bearer token |
| **Emulators** | MAME system, the MAME and CSpect update checks, RS232 ESP emulation with its port and IP address | Launch parameters, extra folders to search for emulators, CSpect's own MCP server, the emulation's verbose mode |
| **Everything else** | | Retro animations, Alien Floyd's, the crash log, **Open config file** |

The MAME, CSpect and RS232 ESP emulation settings each have their own box, in
both modes.

## Updates

**Check for ZX Next Unite updates at startup on Github** *(on by default)* —
looks at the GitHub releases page and offers to download a newer version (or
suggests `git pull` if you run from source). The result is written to the SD
Card tab's log window. There are matching update-check toggles for **CSpect**
and **MAME** further down.

**Check for ZXNextRemote update on itch.io on startup** *(on by default)* —
with an itch.io API key configured and **ZX Next Remote** installed from
itch.io, checks its itch.io page for a newer build and offers to download it.
Every fetched version keeps its own folder under `downloads/itchio/`, and the
newest one there is also what the [NextSync
tab](NextSync-tab#keeping-sync5-and-zx-next-remote-up-to-date) offers to send
to your Next over the wire. Since 9.7.85 this box also governs the answer a
Next gets when its own Unite! browser asks for a newer ZX Next Remote (ZX Next
Remote and ZX Next Transfer 1.21.0, through the [HTTP
bridge](NextSync-tab#the-http-bridge)): unticked, nothing is offered.

## Language

**Application language** — the language of the app's buttons, labels,
checkboxes and tooltips. Seven choices, each shown in its own language:
**English**, **Español**, **Português**, **Polski**, **Русский**, **Čeština**
and **Français**. Changing it re-translates the interface **immediately** — no
restart — and the choice is saved to `hdfg.cfg` (`ui_language`).

**On the very first start** the app looks at your operating system's language:
if it is one of the seven, the interface starts in it right away (otherwise
English) and a 15-second note in the bottom-left corner — written in that
language — tells you it did so and points you here. This happens **once**;
whatever you pick afterwards always wins.

A few things intentionally stay in English:

- **Tab titles** and **dropdown option values** — they double as identifiers
  inside the app.
- Text generated while the app runs — log messages, dialogs and most toasts.

Found a translation that reads oddly? The catalogues are plain
English-to-translation tables in
[`zxnu_i18n.py`](https://github.com/jclauzel/ZX-Next-Unite/blob/main/zxnu_i18n.py) —
corrections are one-line changes and pull requests are very welcome.

## Appearance

| Setting | What it does |
|---|---|
| **Desktop Theme** | **Automatic** (follows your OS), **White mode**, **Dark mode**, **High contrast (black)** or **Custom**. Automatic is the safe choice — it keeps the explorer colours readable on both light and dark desktops. |
| **Local file explorers & App Text Colors** | A row of colour pickers for each item type in the file explorers — *Up Directory* row, *directory name*, *directory type*, *file name*, *extension*, *size* — plus the general app text colour. Pick **Custom** as the theme to make these stick. |
| **Retro log font size** | Text size in the 🎮 Retro pygame log windows. |
| **Background image** | Which background image the app uses, or **Random** for a different one each launch. |
| **Background image opacity (%)** | How strongly it shows through. Turn it down if it distracts from the file lists. |

## File handling

| Setting | What it does |
|---|---|
| **SD Card - Warn when an image is nearly full** | Warns before a transfer that would fill the disk image. |
| **Do not prompt for confirmation on deletion** | Skips the "are you sure?" dialog. Convenient, and exactly as dangerous as it sounds. |
| **Send deleted files to the Recycle Bin (local file explorers)** *(on)* | Deletions in the **local** explorers go to the system Recycle Bin / Trash and can be restored. Deletions *inside* a disk image are always permanent. Needs the optional `Send2Trash` package — the toggle is greyed out without it. |

## Searching the online catalogues

| Setting | What it does |
|---|---|
| **Perform pre-availability check on Downloads (ZXDB & zxArt)** | Tests that a download link actually works before offering it. Slower searches, fewer dead links. |
| **Enable multi API endpoints search** | A search typed into GetIt, ZXDB or zxArt also queries the other two, feeding the [Unite! tab](Unite-tab). |
| **Enable search autocompletion** | Title suggestions as you type in the search boxes. |
| **Gallery search sort ordering preference** | How merged Unite! results are ranked: **GetIt first class** (default, Next-native software on top), **Mixed**, or **Classic** (arrival order). |

## Gallery layout

These apply to every gallery pane — GetIt, ZXDB, zxArt, itch.io, Favorites and
Unite!.

| Setting | Options |
|---|---|
| **Gallery animation** | **On hover** (default), **Timed**, or **None** |
| **Gallery rows per page (min)** | How many rows to fill before paginating |
| **Gallery items per row** | 2, **4** (default), or 8 |
| **Gallery image size** | Small, **Medium** (default), or Large |
| **Gallery slideshow pause time** | How long the full-screen viewer holds each screenshot |

## NextSync

| Setting | What it does |
|---|---|
| **NextSync — when a sent file or directory exists locally** | What happens when the Next pushes a file back (`.sync5 -send`) that you already have: **Prompt** (default), **Overwrite** or **Ignore**. |
| **NextSync HTTP bridge** | Republishes a running [Remote Explorer](NextSync-tab#remote-explorer) session as HTTP routes, so a browser, `curl`, or another Next running `.http` can drive the connected Next's SD card. Needs the optional `flask` package. |
| **Port** | The bridge's port — **80** by default. |
| **Max connections** | Concurrent requests allowed, **1** by default (recommended: extra requests wait their turn rather than being refused). |
| **Require bearer token** | Adds a shared-secret gate. Since 9.7.83 a Next can **ask for the token** (ZX Next Remote / ZX Next Transfer 1.20.0, Settings → Token → **a**): the app asks you, Yes or No, whether to send it to that machine's address, after first offering to tick this box if it is not. See [NextSync → The HTTP bridge](NextSync-tab#the-http-bridge). |

> ⚠️ **The bridge is a LAN-only file server.** It is unencrypted, and
> unauthenticated unless you enable the token — anyone who can reach the port
> can list, download, upload, rename and delete files on the connected Next.
> Run it only on a network you trust and never expose the port to the internet.
>
> Ticking **Require bearer token** mints a random 64-character token (editable,
> with a **Generate** button, saved to `hdfg.cfg`). The bridge then answers only
> requests carrying it in the `ZXNEXTUNITE-BRIDGE-TOKEN` header and returns HTTP
> 401 to everything else. A token already in the field is kept when the box is
> unticked and ticked again; one is made only when the field is empty. It is a
> gate against casual access, **not
> encryption** — the token travels in clear text too. For real protection over an
> untrusted link, tunnel it through a VPN or SSH port-forward. Details:
> [HTTP bridge → Security](https://github.com/jclauzel/ZX-Next-Unite/blob/main/nextsync/sync/server/HTTP_BRIDGE.md#security--treat-it-as-a-lan-only-file-server).

### MCP server (AI agents) — 9.7.57

| Setting | What it does |
|---|---|
| **Enable MCP server** | Starts a [Model Context Protocol](https://modelcontextprotocol.io) server on **this PC only** (127.0.0.1) so an AI agent — Claude Code, Claude Desktop, any MCP client — can drive the app: load or download a disk image, put files into it, start MAME or CSpect on it, start the RS232 ESP emulation, start the NextSync listener, list the Nexts seated on it, push a build to one and run it, read the consoles. Off by default; starts with the app while on. Every tool is the same operation a button performs. |
| **Port** | The server's port — **2050** by default (2048 is NextSync's, 2222 the RS232 ESP emulation's). A running server is restarted on the new port a moment after you stop typing. |
| **Require bearer token** | Every request must carry `Authorization: Bearer <token>` (or the `ZXNEXTUNITE-MCP-TOKEN` header); others get HTTP 401. Ticking it mints a random 64-character token (editable, **Generate** for a new one). |
| **Connect Claude Code with: …** | The one-line setup for the current port and token, selectable — and a **Copy to clipboard** button beside it, so nothing is retyped. |

📖 **Setup, every tool and the two deployment workflows: [MCP server](MCP-server).**

## Emulators

| Setting | What it does |
|---|---|
| **MAME ROM / system** | Which Spectrum Next system MAME should boot |
| **MAME default launch parameters** | Extra command-line options appended at launch |
| **Check for MAME updates at startup** | As with the app's own update check |
| **Launch Mame with Flatpak** *(Linux)* | Run MAME through Flatpak instead of a native binary |
| **Flatpak rom path** | Where the Flatpak sandbox should look for ROMs |
| **RS232 ESP Emulation (Mame)** | Gives the Next emulated by MAME a working ESP (Wi-Fi module), so `.sync5`, ZX Next Remote and the NextZXOS WiFi tools reach your network through this PC. Which card MAME gets is decided at each launch: a MAME build that offers the built-in `esp8266_at` card uses it, and every speed works; any other MAME gets the app's RS232 ESP emulation through its `null_modem` card, where the Next side must use its slow pacing (`.sync5 -s`, ZX Next Remote *Slow*). The log says which. Off by default. |
| **RS232 ESP Emulation (CSpect)** *(9.7.58)* | The same for **CSpect**, with no hardware and at every speed: each launch installs the app's **UARTRS232** plugin beside `CSpect.exe`, starts (or joins) the RS232 ESP emulation and connects the Next's ESP to it. Unticked, CSpect is launched with the plugin told to stay out — the box is the switch, the DLL can stay. With UARTReplacement (a real ESP on a serial port) in the same CSpect folder, this box chooses between the emulated ESP and the real one. Off by default. **Everything about it: [the UARTRS232 plugin](CSpect-UARTRS232-plugin).** |
| **Port** | The port the RS232 ESP emulation listens on — **2222** by default. One emulation serves MAME and CSpect, so this and the next two settings belong to both boxes and are available while either is ticked. |
| **RS232 ESP Emulation verbose mode** | Traces the emulation into the SD Card log window: every AT command, connections, transfer summaries. Chatty — off by default. |
| **IP address shown to the emulated Next** | The address the emulated Next reports as its own (what ZX Next Remote's listener screen and the NextZXOS WiFi wizard show). *Automatic* is this PC's primary address; pick another from the list or type one. A running emulation takes the change live. |
| **CSpect default launch parameters** | Extra command-line options for CSpect |
| **Start CSpect with its MCP server** *(9.7.57)* | CSpect 4.2.0 and later has an MCP server of its own (`-mcp[=port]` on its command line). Ticked, every CSpect launch adds `-mcp=<port>`, so an AI agent can drive the running emulator through CSpect's server while driving the app through the [MCP server](MCP-server) above — two servers, two ports, at the same time. A `-mcp` typed into the launch parameters is replaced while this is on. |
| **Port** | The port CSpect's MCP server is asked for — **2051** by default (next to the app's 2050). |
| **Check for CSpect updates at startup** | As above |
| **CSpect - Discard Beta or Patrons, Builders updates** *(9.7.58)* | CSpect's itch.io page also lists **Beta**, **Patrons** and **Builders** builds. They are password protected — only a few people can install them — yet the startup check offered them like any other build. Ticked, a build whose file name contains *beta*, *patron* or *builder* (any capitalisation) is left out of the check: no prompt for it, and the newest **public** build is the one compared with your installed CSpect. The log says which build was skipped. Off by default. |
| **Disable 'No emulators detected' message at startup** | Silences the startup notice if you don't use emulators |

The per-launch dropdowns — screen size, sound, joystick and so on — live on the
[SD Card Utility tab](SD-Card-Utility-tab) next to the launch buttons, not here.

## Retro and animation

| Setting | What it does |
|---|---|
| **Unite! — Invaders background animation** *(on)* | An animated Space Invaders scene behind the Unite! tab in Retro mode |
| **NextSync — starfield log animation** *(on)* | The twinkling `$`/`£`/`€` starfield behind the NextSync retro log |
| **Alien Floyd's — animated background on all tabs** | Live animation behind every tab — see [Alien Floyd's](Alien-Floyds-tab) |
| **Alien Floyd's — show the full-window tab** | Adds the playable game tab |
| **Show the itch.io tab** *(on)* | Show or hide the [itch.io tab](itch-io-tab). Only meaningful when `itch-dl` is installed. |

All of these need `pygame-ce`; without it the toggles are greyed out with an
install hint.

## Diagnostics

**Enable crash log file generation** — writes `zx-next-unite-crash.log`
alongside the app, capturing low-level crashes that the normal log can't. Off by
default; turn it on if you're reporting a crash.

The **always-on** diagnostic log, `zx-next-unite.log`, needs no setting — it is
always being written, rotating at about 1 MB across 3 files. Attach it to bug
reports.

---

**See also:** [User Manual](User-Manual) · [Installation](Installation) for the
optional packages several of these settings depend on.

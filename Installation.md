# Installation

ZX-Next-Unite is a cross-platform (Windows, Linux, macOS) desktop app written in
Python on top of Qt 6 (PySide6). This page covers everything you need to get it
running, plus the optional emulators and tools it works with.

> **In a hurry?** Download the package for your platform from the
> [Releases page](https://github.com/jclauzel/ZX-Next-Unite/releases) — the
> Windows `.exe`, the Linux x86_64 `.tar.gz` or `.flatpak`, or the macOS
> (Apple Silicon) `.zip` — and run it, no Python needed. Everything below is
> for running from source or for the optional emulators and tools.

## Contents

- [Choosing an install method](#choosing-an-install-method)
- [Option A — Pre-built packages](#option-a--pre-built-packages-easiest)
- [Option B — Install from source (Windows, Linux, macOS)](#option-b--install-from-source-windows-linux-macos)
- [Option C — pipx (from PyPI)](#option-c--pipx-from-pypi)
- [Option D — Flatpak (Linux)](#option-d--flatpak-linux)
- [Option E — Docker](#option-e--docker-the-http-bridge-on-an-always-on-machine)
- [Dependencies explained](#dependencies-explained)
- [Optional components](#optional-components)
  - [CSpect emulator](#cspect-emulator)
  - [hdfmonkey](#hdfmonkey)
  - [MAME emulator](#mame-emulator)
    - [How the app finds MAME](#how-the-app-finds-mame)
    - [Windows — automatic install](#windows--automatic-install)
    - [Linux / macOS — install it yourself](#linux--macos--install-it-yourself)
    - [The Spectrum Next boot ROM (required)](#the-spectrum-next-boot-rom-required)
    - [Choosing the system and launch options](#choosing-the-system-and-launch-options)
    - [Launching MAME via Flatpak (Linux)](#launching-mame-via-flatpak-linux)
  - [Spectrum Next system images (HDF)](#spectrum-next-system-images-hdf)
  - [OpenAL (sound, Windows)](#openal-sound-windows)
  - [Mono (.NET runtime — Linux/macOS only)](#mono-net-runtime--linuxmacos-only)
- [NextSync — the `.sync5` dot command](#nextsync--the-sync5-dot-command)
- [Building the standalone executable](#building-the-standalone-executable)
- [Troubleshooting](#troubleshooting)
- [Supporting the tools this builds on](#supporting-the-tools-this-builds-on)

---

## Choosing an install method

| You are on… | Recommended method |
|---|---|
| **Windows**, just want to run it | [Option A — download the package](#option-a--pre-built-packages-easiest) |
| **Linux (x86_64)** or **macOS (Apple Silicon)**, just want to run it | [Option A — download the package](#option-a--pre-built-packages-easiest) (since v9.1.9) |
| **Linux (x86_64)**, prefer a sandboxed desktop install with menu integration | [Option D — Flatpak](#option-d--flatpak-linux) (since v9.4.5) |
| A home server or NAS, for the NextSync HTTP bridge | [Option E — Docker](#option-e--docker-the-http-bridge-on-an-always-on-machine) |
| Any platform, want the latest/dev version or to tinker | [Option B — from source](#option-b--install-from-source-windows-linux-macos) |
| Any platform with Python 3.10+, prefer a package manager | [Option C — pipx](#option-c--pipx-from-pypi) |
| **Linux / macOS on another architecture** (e.g. Intel Mac, ARM Linux) | [Option C — pipx](#option-c--pipx-from-pypi) or [Option B — from source](#option-b--install-from-source-windows-linux-macos) |

---

## Option A — Pre-built packages (easiest)

Since **v9.1.9** every release carries a package per platform, built by CI from
the tagged source:

1. Go to the [Releases page](https://github.com/jclauzel/ZX-Next-Unite/releases).
2. Download and run the package for your platform:
   - **Windows** — `zx-next-unite-v9.x.x.exe`: just run it.
   - **Linux (x86_64)** — `zx-next-unite-v9.x.x-linux-x86_64.tar.gz`: extract
     with `tar xzf` and run the binary inside (the executable bit is
     preserved by the tarball).
   - **macOS (Apple Silicon)** — `zx-next-unite-v9.x.x-macos-arm64.zip`:
     extract and start the app. It is not code-signed, so the **first** launch
     needs right-click → **Open** in Finder (or `xattr -cr` on the `.app`) to
     get past Gatekeeper.
3. (Optional) Also download the **`sync5`** dot command if you want to use
   [NextSync](#nextsync--the-sync5-dot-command) with a real Spectrum Next.
4. No Python or extra libraries required — and the app's built-in update check
   offers you each new release with the right package for your platform.

You can still add the optional emulators/tools described in
[Optional components](#optional-components) later.

---

## Option B — Install from source (Windows, Linux, macOS)

### 1. Prerequisites

- **Python 3.10 or newer** — the floor the CI test suite runs on (it also
  tests 3.13, which is what the release binaries bundle). The stock Python of
  Ubuntu 22.04 / Debian 12 and later works out of the box. Otherwise download
  from [python.org/downloads](https://www.python.org/downloads/). On Windows,
  tick **"Add python.exe to PATH"** in the installer.
- **git** (or download the source as a ZIP from GitHub).

### 2. Get the code

```bash
git clone https://github.com/jclauzel/ZX-Next-Unite
cd ZX-Next-Unite
```

### 3. Create a virtual environment (recommended)

A virtual environment keeps these dependencies out of your system Python. It is
optional but recommended — and much safer than installing into system Python.

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install the dependencies

Using the requirements file (installs PySide6 plus the optional extras):

```bash
python -m pip install -r REQUIREMENTS.txt
```

…or install them explicitly:

```bash
python -m pip install PySide6 pygame-ce itch-dl flask send2trash
```

> Only **PySide6** is strictly required; `pygame-ce`, `itch-dl`, `flask` and
> `send2trash` are optional (see [Dependencies explained](#dependencies-explained)).

To update later:

```bash
python -m pip install --upgrade PySide6 pygame-ce itch-dl flask send2trash
```

### 5. Run it

```bash
python zx-next-unite.py
```

On Linux/macOS use `python3 zx-next-unite.py`.

> **Note:** the script name is lower-case `zx-next-unite.py`. This matters on
> Linux and macOS, where filenames are case-sensitive.

### Linux / macOS extra step

CSpect is a .NET application, so to launch it you also need **Mono** — see
[Mono](#mono-net-runtime--linuxmacos-only) below. You do not need Mono if you
only use MAME or don't use an emulator at all.

---

## Option C — pipx (from PyPI)

Since **v9.1.9** the app is on [PyPI](https://pypi.org/project/zx-next-unite/),
so with Python 3.10+ and [pipx](https://pipx.pypa.io/) installed it is one
line on any platform:

```bash
pipx install "zx-next-unite[full]"
```

This installs the **`zx-next-unite`** command (and **`nextsync5`**, the
standalone command-line NextSync server) into an isolated environment that
`pipx upgrade zx-next-unite` keeps up to date. Drop `[full]` for a minimal
install without the optional extras (retro pygame views, the itch.io tab,
Recycle-Bin deletes, the NextSync HTTP bridge).

Compared to Option B this needs no git checkout and cannot conflict with
other Python software on your system. The optional emulators/tools work the
same way — see [Optional components](#optional-components).

---

## Option D — Flatpak (Linux)

Since **v9.4.5** every release also carries a self-contained **Flatpak
bundle**, `zx-next-unite-v9.x.x-linux-x86_64.flatpak`, built by CI from the
tagged source. Unlike the tarball it needs no extraction, integrates with
your desktop's application menu, and ships **all four optional extras**
(pygame-ce retro modes and Alien Floyd's, the itch.io tab, the NextSync HTTP
bridge, Recycle-Bin deletes) — nothing is greyed out.

1. Download `zx-next-unite-v9.x.x-linux-x86_64.flatpak` from the
   [Releases page](https://github.com/jclauzel/ZX-Next-Unite/releases).
2. **Install** it. The flathub remote is only needed the first time, so the
   KDE runtime dependency can be fetched:

   ```bash
   flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   flatpak install --user zx-next-unite-v9.x.x-linux-x86_64.flatpak
   ```

3. **Run** it — from your desktop's application menu (**ZX Next Unite**), or:

   ```bash
   flatpak run io.github.jclauzel.ZXNextUnite
   ```

**Updating:** the in-app update check deliberately stands down inside a
Flatpak, so download the newer release's bundle and install it over the old
one — your settings, downloads and installed tools are kept:

```bash
flatpak install --user --reinstall zx-next-unite-v9.x.x-linux-x86_64.flatpak
```

**Uninstalling:**

```bash
flatpak uninstall --user io.github.jclauzel.ZXNextUnite
```

Add `--delete-data` to also remove the app's settings, logs and downloads
(they live under `~/.var/app/io.github.jclauzel.ZXNextUnite/`).

Good to know inside the sandbox:

- `hdfg.cfg`, the logs and the `downloads/` tree live under
  `~/.var/app/io.github.jclauzel.ZXNextUnite/data/zx-next-unite/` instead of
  next to the app.
- **CSpect** (e.g. installed from the itch.io tab) is launched through the
  **host's** Mono — install Mono on your system as usual, see
  [Mono](#mono-net-runtime--linuxmacos-only).
- **[Launching MAME via Flatpak](#launching-mame-via-flatpak-linux)** works
  from inside the sandbox too — the launch is delegated to the host.

---

## Option E — Docker (the HTTP bridge, on an always-on machine)

The [Docker image](https://github.com/jclauzel/ZX-Next-Unite/blob/main/docker/README.md)
runs the app's servers with no window, on anything that runs Docker: a home
server, a NAS, or Docker Desktop on Windows and macOS (64-bit Intel/AMD). Its
main use is the **[NextSync HTTP bridge](https://github.com/jclauzel/ZX-Next-Unite/blob/main/nextsync/sync/server/HTTP_BRIDGE.md)**,
as a proxy for your Next:

- **to the internet** — the *Unite!* browser of ZX Next Remote lists GetIt,
  ZXDB and zxArt, and downloads from them, through the bridge;
- **to another Next** — a Next (its `.http` command), or anything that speaks
  HTTP, reads and writes the SD card of a Next that runs `.sync5`.

### 1. Start it

```bash
docker run -d --name zxnu --restart unless-stopped -p 80:80 -p 2048:2048 -v zxnu-data:/data jclauzel/zx-next-unite
```

Port 80 is the HTTP bridge and 2048 the NextSync listener; `zxnu-data` keeps
the settings and downloads. It [updates itself](#updating-automatic).

### 2. Check it

Open `http://localhost/u/hello` on that computer: `OK unite-browser 1 …` says
the bridge is up. `docker logs -f zxnu` shows what it is doing.

### 3. Point your Next at it

On the Next, give the address **of the computer that runs Docker** (such as
`192.168.1.20`). The addresses the container shows (`172.17.x.x`) are its own,
and a Next cannot reach them.

> ⚠️ **Anyone on your network can use the bridge**, which reads, writes and
> deletes files on a connected Next, unless you set a token (below). Keep it on
> your home network: never open its port to the internet.

### Choosing what runs

Switches go at the end of the `docker run` line. With none of them, all three
servers run:

| Switch | Effect |
|---|---|
| `-httpserver` | start the HTTP bridge |
| `-nserver` | start the NextSync listener |
| `-mcpserver` | start the [MCP server](MCP-server) |
| `-allservers` | start all three |
| `-httpserverbearertoken <token>` | the bridge requires this token; without this switch, it requires none |
| `-itchioapikey <key>` | connect to itch.io, so that your own library is in the searches too |
| `-noautoupdate` | do not update the app at start ([below](#updating-automatic)) |

For example, the bridge alone, with a token:

```bash
docker run -d --name zxnu -p 80:80 -v zxnu-data:/data jclauzel/zx-next-unite -httpserver -httpserverbearertoken mysecret
```

They override the saved settings for that run. All but `-noautoupdate` work
without Docker too, where `-headless` starts the app with no window:
`python zx-next-unite.py -headless -httpserver`.

### The app itself, in your browser

```bash
docker run -d --name zxnu-app -p 127.0.0.1:6080:6080 -v zxnu-data:/data -v "/path/to/your/files:/sync" jclauzel/zx-next-unite app
docker logs zxnu-app
```

The log shows the link to open, with its password. Your folder is `/sync` in
the app. CSpect and MAME are not in the image: run them on your computer.

### Updating (automatic)

Each time the container starts, it looks on GitHub for a newer release of
ZX-Next-Unite. When there is one, it downloads it first and starts that. So to
update:

```bash
docker restart zxnu
```

- It looks only when it starts: a container left running stays as it is.
- With no network, or with a release that does not load, it starts the version
  it already has; `docker logs zxnu` says which.
- Your settings are not touched.
- **To opt out**, add `-noautoupdate` at the end of the `docker run` line: the
  app then runs as it is in the image.

### What happens at start

The image's startup script reads what comes after the image's name:

| After the image's name | What starts |
|---|---|
| nothing, or switches | the app with no window, with the servers named, or all three |
| `app`, then switches | the app with its window, in your browser |
| anything else | that command: `nextsync5` (the command-line NextSync server), `bash`… |

In the first two cases it updates the app first, unless `-noautoupdate` is
there. The container stops when the app does.

Every option:
[docker/README.md](https://github.com/jclauzel/ZX-Next-Unite/blob/main/docker/README.md).

---

## Dependencies explained

| Package | Required? | What it enables |
|---|---|---|
| **PySide6** | **Required** | The Qt 6 GUI toolkit the whole app is built on. |
| **pygame-ce** | Optional | The retro 8-bit log windows and the "Alien Floyd's" animated background/tab. The app runs fine without it. |
| **itch-dl** | Optional | The itch.io tab (browse/install your itch.io collections). The tab only appears when this package is installed. Provided by [itch-dl](https://github.com/DragoonAethis/itch-dl) (MIT). |
| **flask** | Optional | The NextSync HTTP bridge — the web server that lets a Next drive another Next's SD card via the `.http` dot command. Its Settings toggle is greyed out until this package is installed. Provided by [Flask](https://flask.palletsprojects.com/) by the Pallets team (BSD-3-Clause). |
| **send2trash** | Optional | The "Send deleted files to the Recycle Bin" option — files deleted in the local file explorers go to the system Recycle Bin / Trash instead of being removed permanently. Its Settings toggle is greyed out until this package is installed. Provided by [Send2Trash](https://github.com/arsenetar/send2trash) by Andrew Senetar and contributors (originally Virgil Dupras, BSD). |

All five are installed by `pip install -r REQUIREMENTS.txt`.

---

## Optional components

None of these are needed to start the app, but they unlock the emulator and
disk-image features.

### CSpect emulator

CSpect by Mike Dailly is the recommended emulator. There are two ways to set it up:

- **Automatic (recommended):** if you own CSpect on itch.io, enter your itch.io
  **API key** in the app, open the itch.io tab, select **CSpect** and click
  **Install**. Because CSpect ships with `hdfmonkey` for every platform, this
  leaves you fully set up — **no separate hdfmonkey install needed**.
- **Manual:** download CSpect and either extract it into the app's folder or make
  sure it is reachable via your OS `PATH`. Download from
  [mdf200.itch.io/cspect](https://mdf200.itch.io/cspect) or
  [cspect.org](http://www.cspect.org).

**Required ROMs:** the two Spectrum Next ROM files **`enNextZX.rom`** and
**`enNxtMMC.rom`** must be placed in the **root folder of CSpect**. They are
normally included in the CSpect download.

For sound/music playback on Windows you also need
[OpenAL](#openal-sound-windows).

To give the Next inside CSpect **network access** (`.sync5`, ZX Next Remote)
without a USB ESP module, tick *RS232 ESP Emulation (CSpect)* in Settings —
the app installs its **UARTRS232** plugin for you, and offers it right after an
itch.io CSpect install. See
[the UARTRS232 plugin](CSpect-UARTRS232-plugin) *(9.7.58)*.

On **Linux/macOS** you additionally need [Mono](#mono-net-runtime--linuxmacos-only).

### hdfmonkey

`hdfmonkey` (by Matt Westcott) is the external tool used for all HDF disk-image
operations. **You only need to install it separately if you did *not* install
CSpect via itch.io** (that package already bundles it).

- If `hdfmonkey` is missing, the app shows an error in the log and a
  **Download and install HDF Monkey** button (bottom-right). Clicking it
  fetches the pre-compiled build from the specnext.com forum and unpacks the
  binary for your platform — **Windows, Linux and macOS** (Intel and Apple
  Silicon) — into the app's `downloads/hdfmonkey/` folder automatically.
- If that download is blocked (firewall / no internet), download it on another
  machine and copy the binary next to the app, or build it from source
  following [github.com/gasman/hdfmonkey](https://github.com/gasman/hdfmonkey).

### MAME emulator

[MAME](https://www.mamedev.org/) is the alternative emulator. Mainline MAME
includes ZX Spectrum Next support (the `tbblue` machine and the various
`specnext_ks*` kickstart variants), so a current MAME build can boot your Next
image directly. The Spectrum Next side of MAME is documented on the official
Spectrum Next wiki:
[wiki.specnext.dev/MAME:Installing](https://wiki.specnext.dev/MAME:Installing).

#### How the app finds MAME

At startup ZX-Next-Unite looks for a MAME executable in two places and uses the
first hit:

- a build inside the app's own **`downloads/mame`** folder, and
- whatever **`mame`** is on your OS **`PATH`**.

On **Linux/macOS** `downloads/mame` is checked **first** (so a build you drop
there is preferred over an older `mame` from your distro/`PATH`). On **Windows**
the order is reversed — `PATH` first, then `downloads/mame`.

When MAME is found, the **SD Card** tab shows a **🕹 Launch Mame** button and the
MAME options group. When it isn't found, Windows shows an **⬇ Install MAME**
button in its place (see below); Linux/macOS simply hide the group until a MAME
is available.

#### Windows — automatic install

If MAME isn't found on a 64-bit Windows PC, click **⬇ Install MAME** on the SD
Card tab. The app fetches the latest **official** MAME release for your CPU
(x64 / arm64) from the [mamedev/mame](https://github.com/mamedev/mame/releases)
GitHub releases and unpacks it into `downloads/mame` — no 7-Zip or other tools
required. Progress is shown in the SD Card log window, and the Launch button
appears as soon as it finishes (no restart needed).

A startup update check — **Settings → "Check for a newer MAME version at
startup"** (on by default) — offers to update your app-installed MAME when a
newer release is published.

#### Linux / macOS — install it yourself

MAME publishes **no official pre-built binary** for Linux or macOS (the GitHub
release only carries Windows binaries), so the app **does not auto-install** MAME
there — it only detects one you provide. Install MAME with:

- **Linux:** your distribution's package manager (e.g. `sudo apt install mame`),
  or **Flatpak** from Flathub — see
  [Launching MAME via Flatpak](#launching-mame-via-flatpak-linux) below.
- **macOS:** `brew install mame` (Homebrew), the SDLMAME builds at
  [sdlmame.lngn.net](https://sdlmame.lngn.net/), or build from source.

> **Tip:** you can also drop a self-built or downloaded MAME into the app's
> `downloads/mame` folder — on Linux/macOS it is preferred over an older `mame`
> on your `PATH`.

#### The Spectrum Next boot ROM (required)

MAME needs the Spectrum Next **boot ROM** package to start the machine — without
it MAME aborts with a "required files are missing" error. It is a small zip
named **`tbblue.zip`** holding the IPL boot ROMs that live inside the FPGA core
on real hardware: build artefacts of the published, GPLv3 FPGA sources, not
Spectrum machine ROMs. Two ways to get it:

- **Build it yourself (recommended).** The repository's
  [MAME ROM how-to](https://github.com/jclauzel/ZX-Next-Unite/blob/main/extra/MAME_ROM_HOWTO_CREATE.md)
  explains which four `boot-*.bin` files go in it and why, and carries scripts
  for Windows, Linux and macOS that fetch them from the official FPGA
  repository, verify every hash and package them. Its v3.02.04 pair is the
  **final** build: the pair MAME has shipped since 0.267 turned out to be a
  release candidate (RC). Two consequences, both expected:
  - **Official MAME (up to 0.289)** still hashes the RC, so `-verifyroms`
    reports the two 30204 files as `INCORRECT CHECKSUM` and every windowed
    start shows a red "ROMs/disk images for this system are incorrect" box.
    Press any key and the machine boots, on the final boot ROM.
  - **A MAME built from the holub fork** (the Next driver's upstream since
    July 2026) boots the final pair with no warning, but its two RC BIOS
    options, `rc30204` and `rc30204ab`, need files the package does not have.

  The RC is left out on purpose (since 2026-11-12): MAME finds a zip member by
  its CRC before its name, so an archive that also held the RC made official
  MAME boot the RC, never the final pair. The how-to has the measurements and
  how to tell which boot ROM MAME loaded.
- **The ready-made package on the SpecNext forum:**
  [forum/download/file.php?id=1164](https://www.specnext.com/forum/download/file.php?id=1164),
  the download the SpecNext wiki's MAME page points at (it sits behind an
  anti-robot check, so open it in a browser). Be aware that its v3.02.04 boot
  ROM is the **old release candidate**, under the names the final pair now
  uses: MAME 0.267 to 0.289 accept it with no warning and boot the RC, while
  a MAME built from the holub fork reports its two 30204 files as
  `INCORRECT CHECKSUM` and boots the RC with that warning. Build the how-to's
  package to run the final 3.02.04 boot ROM.

Place `tbblue.zip` in MAME's **`roms`** folder:

- an app-installed Windows build: `downloads/mame/roms/`
- a Flatpak launch: the **Flatpak rom path** you set (see below)
- any other build: its own `roms` directory (or a folder you pass with
  `-rompath`)

> **Do not extract `tbblue.zip`.** MAME looks for the **zip file itself** when the
> `tbblue` machine is selected. Use only a legally obtained ROM.

#### Choosing the system and launch options

- **Settings → MAME** lets you pick the **ROM / system** (`tbblue`,
  `specnext_ks1`, `specnext_ks2`, `specnext_ks3`) and edit the default MAME
  **launch parameters**.
- The **MAME group** on the SD Card tab has per-launch options — aspect ratio,
  sound, mouse, joystick, and an ESC-key toggle (passes `-confirm_quit`). At
  launch the app runs MAME as `mame <system> <your parameters + these options>
  -hard1 <your image>`, so the loaded disk image is always the last argument.

#### Launching MAME via Flatpak (Linux)

On Linux the easiest way to get a current MAME is
[Flathub](https://flathub.org/apps/org.mamedev.MAME). ZX-Next-Unite can launch
that sandboxed build directly.

1. **Install MAME from Flathub:**

   ```bash
   flatpak install flathub org.mamedev.MAME
   ```

2. **Put the boot ROM where MAME can read it.** Create a roms folder in your home
   directory and drop `tbblue.zip` (unextracted) into it:

   ```bash
   mkdir -p ~/roms   # then copy tbblue.zip into ~/roms
   ```

3. **Enable it in the app.** Open **Settings → MAME**, tick **Launch Mame with
   Flatpak**, and set **Flatpak rom path** to the folder from step 2 (it defaults
   to `~/roms`). All settings are saved to `hdfg.cfg`.

4. Every **Launch Mame** button — on the SD Card tab and in the online-library
   item viewers (GetIt, ZXDB, zxArt, Unite!, itch.io) — now reads **Launch Mame
   (flatpak)** and starts MAME as:

   ```
   flatpak run org.mamedev.MAME <system> <your parameters + options> -rompath <your rom path> -hard1 <your image>
   ```

   No locally installed MAME binary is needed in this mode. It also works when
   ZX-Next-Unite itself is installed as a Flatpak
   ([Option D](#option-d--flatpak-linux)) — the launch is delegated to the
   host's `flatpak` through the Flatpak portal.

> **Flatpak sandboxing.** The Flatpak MAME runs sandboxed, so it can only read
> files in the directories it has been granted. Your **rom path** and the
> **disk image** must be readable inside the sandbox. Paths under your home
> directory usually work out of the box; for anything elsewhere, grant access
> with [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal) or, e.g.:
>
> ```bash
> flatpak override --user --filesystem=/path/to/your/images org.mamedev.MAME
> ```

### Spectrum Next system images (HDF)

You need a Spectrum Next system image (an `.img` or `.hdf` file — think of it as
an ISO that contains everything the machine needs to boot). Three ways to get
one, the first two on the **SD Card Utility** tab:

- **Create NextZXOS Image** *(9.7.65)* builds a fresh card from scratch: you
  pick 2, 4 or 8 GB and where to save it, and the app reads the latest
  System/Next distribution page on specnext.com, downloads the distribution zip
  it names (once; it is checked against the checksum the page prints and kept
  under `downloads/nextzxos/`), creates the image with hdfmonkey as **FAT32
  whatever the size**, copies the distribution in and loads it. Both CSpect and
  MAME boot the result. The button shows when hdfmonkey is available.
- **Download NextZXOS Image** fetches a ready-made image from
  [zxnext.uk/hosted](https://zxnext.uk/hosted/), for example
  [cspect-next-2gb.zip](https://zxnext.uk/hosted/index_files/hdfimages/cspect-next-2gb.zip),
  and loads it.
- Or load any image you already have with **Select NextZXOS disk Image**.

> **The official 26.11a "image for emulators"**
> ([sn-emulator-26.11a.zip](https://www.specnext.com/latestdistro/)) boots in
> CSpect but **not in MAME**: it is FAT32 with fewer than the 65,525 clusters
> FAT32 requires, and the Next firmware's card driver reads such a volume as
> FAT16 under MAME, stopping at `Error opening 'menu.ini/.def'` (CSpect never
> runs that firmware, which is why it does not notice). Load it and the app
> says so and offers **Rebuild for MAME**; the same action is **Make this image
> MAME-bootable…** in the image pane's right-click menu — see the
> [SD Card Utility tab](SD-Card-Utility-tab#troubleshooting).

### OpenAL (sound, Windows)

For CSpect audio on Windows, install the OpenAL runtime from
[openal.org](https://openal.org/).

### Mono (.NET runtime — Linux/macOS only)

CSpect is written for .NET, so on Linux/macOS you need Mono to run it:

- **Debian / Ubuntu:** `sudo apt install mono-complete`
- **macOS:** install the Mono package from
  [mono-project.com](https://www.mono-project.com/download/stable/) (or
  `brew install mono`).

> **Flatpak note:** when ZX-Next-Unite runs as a Flatpak
> ([Option D](#option-d--flatpak-linux)), install Mono on the **host** exactly
> as above — the app launches CSpect on the host through the Flatpak portal,
> so no Mono is needed (or possible) inside the sandbox.

See also the Spectrum Next Linux setup guide:
[wiki.specnext.dev/Development_Tools:Linux_setup](https://wiki.specnext.dev/Development_Tools:Linux_setup).

---

## NextSync — the `.sync5` dot command

NextSync lets you push files over Wi-Fi from your PC to a **real** Spectrum Next
(a Kickstarter machine or clone with an ESP Wi-Fi module). ZX-Next-Unite
implements the **server** side; your Next runs a **dot command** that connects to
it over TCP port **2048**.

- **Current command: `.sync5`** — grab it from the
  [Releases page](https://github.com/jclauzel/ZX-Next-Unite/releases). It adds the
  Sync4 protocol: faster transfers *and* the ability to send files **back** from
  the Next to the PC:

  ```
  .sync5 <PC address>                  # first run / new PC: save it, then listen
  .sync5                               # 5.9.19+: remote file server (listener)
  .sync5 -listen                       # the same, its older name (short: -l or -L)
  .sync5 -legacy                       # one-way folder sync from the PC
  .sync5 -send <file|directory>        # push from Next → PC
  .sync5 -send myFile.nex -fast        # with a speed hint
  .sync5 -h                            # every option
  ```

  A plain `.sync5` against the **classic** server (5.9.19+) does the one-way
  sync, as it always has: the server turns the listener's greeting down and the
  dot syncs on the same connection. Only `-listen` / `-l` / `-L` never fall back.

  Speed hints: `-slow`, `-default`, `-fast` (no separate `syncfast` / `syncslow`
  commands needed).
- **Legacy command: `.sync`** — the older PC → Next-only dot command still works,
  so nothing breaks if you keep using it. Backward compatibility is provided by
  the Sync3 protocol.

### Setting it up

1. Copy the **`.sync5`** dot file into the **`/dot`** folder on the root of your
   Spectrum Next SD card and reboot the Next.
2. Make sure Wi-Fi is fully set up and that your Next and the PC running
   ZX-Next-Unite are on the **same network**, with no firewall blocking
   **inbound TCP 2048** on the PC.
3. In ZX-Next-Unite, open the **NextSync** tab, select the root folder you want to
   sync, and click **Start NextSync server**. Tip: for the first run, enable
   **Sync once** so the server stops after a single sync while you verify things.
4. The log window shows this machine's IP address(es). The first time, run
   `.sync5 <that address>` on the Next: it saves the address and connects
   straight away (a `.sync5` with no address saved answers
   `No server set - .sync5 <ip>`).
   (On Linux/macOS run `ifconfig` / `ip addr` if you need to list all IPs.) The
   Next stores this in `C:/sys/config/nextsync.cfg`; change it later by editing
   that file or running `.sync5 <new-ip>`.
5. Click **Yes, start NextSync server** on the PC, then run `.sync5` on the Next.
   Your Next connects and the files transfer.

The usual `syncignore.txt` / `syncpoint.dat` logic applies for controlling what
gets synced — see [Jari Komppa's original documentation](https://github.com/jarikomppa/specnext/tree/master/sync).

### Building the dot from source

The `.sync5` source lives under `nextsync/sync` in this repo. There are **two**
ways to build it, from the same `nextsync.c` / `gfx.c` protocol code:

**1. Classic build (SDCC).** The original build. Requires **SDCC 4.5.0**; on
Windows run `nextsync/sync/build.ps1`. This produces a standard esxDOS/NextZXOS
dot command, which loads at `$2000` and must fit the **8 KB** limit
(`$2000–$3FFF`). The command has grown to sit right against that ceiling.

**2. dotN build (z88dk) — removes the 8 KB limit.** Under
[`nextsync/sync/z88dk/`](https://github.com/jclauzel/ZX-Next-Unite/tree/main/nextsync/sync/z88dk)
is a parallel build of the same command as a **"dotN"** command, which is **not**
bound by the 8 KB limit: [appmake](https://z88dk.org) splits it into the 8 KB
page at `$2000` **plus** overflow pages that the dotN loader allocates from
NextZXOS and maps into extra banks at run time. Requires [z88dk](https://z88dk.org)
(e.g. installed at `C:\z88dk`); on Windows run `nextsync/sync/z88dk/build_dotn.ps1`.
The SDCC build is kept as the known-good fallback. See
[`nextsync/sync/z88dk/README.md`](https://github.com/jclauzel/ZX-Next-Unite/blob/main/nextsync/sync/z88dk/README.md)
for the memory model and build details.

The **`.sync5` remote file explorer** (Home → *Remote file explorer*; a plain
**`.sync5`** since 5.9.19, and **`.sync5 -listen`**, **`.sync5 -l`** and **`.sync5 -L`** still do exactly the same thing) is provided by this z88dk
dotN build — it needs the extra room the dotN gives, so it is not available in the
classic SDCC build. Press **BREAK** (Caps Shift + Space) on the Next to end a
listener session cleanly; it always waits for any in-progress transfer to finish
first, so no file or directory is corrupted.

A command-line server (`nextsync5.py`, at the repository root) is also
available and supports `-send`, a full `-listen` console (including the
remote self-update — see the [NextSync tab](NextSync-tab#keeping-sync5-and-zx-next-remote-up-to-date)
page) and Ctrl-C.

- Original NextSync source: <https://github.com/jarikomppa/specnext/tree/master/sync>
- Original `.sync` v1.2 release: <https://github.com/Threetwosevensixseven/specnext/releases/tag/nextsync_v1.2>
- Announcement thread: <https://www.specnext.com/forum/viewtopic.php?f=17&t=1715>
- z88dk dotN command reference: <https://www.cs.hmc.edu/~oneill/specnext/dot-cmds.html>

---

## Building the standalone executable

The pre-built packages offered in **Option A** are produced with
[PyInstaller](https://pyinstaller.org) by the release workflow
([`.github/workflows/release.yml`](https://github.com/jclauzel/ZX-Next-Unite/blob/main/.github/workflows/release.yml)),
which builds all three platforms from the tagged source on every release. You
only need PyInstaller if you want to build a package yourself; running from
source (**Option B**) never requires it.

Install PyInstaller into the same environment as the app:

```
python -m pip install pyinstaller
```

Then build (this is the same command CI runs):

```
pyinstaller --clean --onefile --windowed --noupx --collect-all itch_dl --collect-all bs4 zx-next-unite.py
```

- `--onefile` — a single self-contained executable.
- `--windowed` — no console window (GUI app).
- `--noupx` — skip UPX compression (a smaller download is not worth the
  antivirus false positives UPX-packed executables tend to trigger; drop the
  flag and add `--upx-dir <folder>` with [UPX](https://upx.github.io/) if you
  prefer a smaller personal build).
- `--collect-all itch_dl --collect-all bs4` — fully bundle `itch-dl` and its
  dependency Beautiful Soup so the optional itch.io feature works in the frozen
  build (a bare `import itch_dl` does not pull in its submodules).

The result is `dist/zx-next-unite.exe` (Windows), `dist/zx-next-unite` (Linux)
or `dist/zx-next-unite.app` (macOS).

> **Tip — always add `--clean` when rebuilding after updating the code.**
> PyInstaller's incremental build cache can otherwise mix a freshly analysed
> module with a stale cached copy of another, producing a confusing
> `ImportError: cannot import name … from …` at startup even though the source
> is correct. `pyinstaller --clean …` wipes the cache first and avoids it.

- **`hdfmonkey` missing and the auto-download fails.** This is almost always a
  firewall blocking outbound calls from `python.exe` (or the app executable).
  Either allow it temporarily (e.g. in Windows Defender Firewall), or fetch
  `hdfmonkey` on another machine and copy the binary next to the app — on
  Windows [hdfmonkey_windows.zip](https://uto.speccy.org/downloads/hdfmonkey_windows.zip),
  on Linux/macOS build it from
  [github.com/gasman/hdfmonkey](https://github.com/gasman/hdfmonkey).
- **App won't start / import errors.** Confirm PySide6 installed into the *same*
  Python you're launching with (activate your venv first). A recent Python 3 is
  required — see [Prerequisites](#1-prerequisites).
- **CSpect won't launch on Linux/macOS.** You need Mono — see
  [Mono](#mono-net-runtime--linuxmacos-only).
- **Filenames with special characters** (e.g. single quotes) on the Next image may
  not download correctly.
- **ESP / Wi-Fi transfer errors during NextSync.** If your connection is unstable,
  reduce the transfer speed (the **Slow transfer** option, or `-slow`).
- **`Timer` messages in the console during NextSync** can be safely ignored.
- **Still stuck with NextSync?** Try Jari Komppa's original command-line
  `nextsync.py` first — if that syncs, ZX-Next-Unite should too, since it shares
  the same code base. His setup guide is in `nextsync.txt` inside the
  [nextsync v1.2 release](https://github.com/Threetwosevensixseven/specnext/releases/tag/nextsync_v1.2).

> **Resetting settings:** all options are stored in a single `hdfg.cfg` file
> created next to the app. To reset everything, back up and delete that file.

---

## Supporting the tools this builds on

ZX-Next-Unite stands on the shoulders of others' work — please consider
supporting them:

- **CSpect** by Mike Dailly — [itch.io](https://mdf200.itch.io/cspect) ·
  [Patreon](https://www.patreon.com/mikedailly) · [blog](https://dailly.blogspot.com/)
- **hdfmonkey** by Matt Westcott — [github.com/gasman/hdfmonkey](https://github.com/gasman/hdfmonkey)
- **NextSync** by Jari Komppa — [github.com/jarikomppa/specnext](https://github.com/jarikomppa/specnext)
- **itch-dl** by Dragoon Aethis — [github.com/DragoonAethis/itch-dl](https://github.com/DragoonAethis/itch-dl)
- **Flask** by the Pallets team — [flask.palletsprojects.com](https://flask.palletsprojects.com/) · [github.com/pallets/flask](https://github.com/pallets/flask)
- **Send2Trash** by Andrew Senetar and contributors (originally Virgil Dupras) — [github.com/arsenetar/send2trash](https://github.com/arsenetar/send2trash)

The pre-built packages are produced with this build-time tool (needed only to
package the standalone executables, not to run ZX-Next-Unite from source):

- **PyInstaller** by the PyInstaller Development Team — bundles the app and all
  of its dependencies into a single standalone executable —
  [pyinstaller.org](https://pyinstaller.org) · [github.com/pyinstaller/pyinstaller](https://github.com/pyinstaller/pyinstaller)

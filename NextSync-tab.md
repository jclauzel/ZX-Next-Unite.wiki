# The NextSync tab

> **In one line:** send files from your PC to a real ZX Spectrum Next over
> Wi-Fi — and browse the Next's SD card from your desk.

This tab is for **real hardware owners** whose Next has an ESP Wi-Fi module
(KS1, KS2 or a clone). No card removal, no card reader.

The way it works is worth understanding, because it explains most of the
confusion new users hit: **your PC is the server and the Next is the client.**
The app sits and waits; nothing happens until you type a `.sync5` command on the
Next itself. If you start the server and nothing seems to happen, that is why —
the Next has to call in.

If you use an emulator rather than real hardware, you want the [SD Card Utility
tab](SD-Card-Utility-tab) instead.

## Two modes

Two sub-tabs are two different ways of using the same connection, and the app
reopens in whichever you used last. **Classic sync** is labelled **🔄 Legacy
NextSync** in the app since 9.7.80, and is hidden until you tick **Enable legacy
NextSync tab** in [Settings](Settings-tab#basic-and-advanced-mode) (**Advanced** mode).

| Mode | What it is | Use it when |
|---|---|---|
| **🔄 Classic sync** | One-way folder sync, PC → Next. You pick a folder; everything in it is pushed to the Next, and later runs only send what changed. | You keep a "Next stuff" folder on your PC and want the Next to mirror it. |
| **🗂 Remote Explorer (NextSync)** | A two-pane file manager where the right pane is the Next's real SD card. The sub-tab is labelled "Remote Explorer (NextSync)" since 9.7.84; this page calls it Remote Explorer. | You want to poke around the Next's card, grab a file *off* it, or tidy up its folders. |

## Before you start: the dot command

Your Next needs a **dot command** in its `/dot` folder. The current one is
**`.sync5`**, which speaks the faster, bidirectional Sync4 protocol. The older
`.sync` still works for PC → Next only.

Since `.sync5` 5.9.19 a plain **`.sync5`** starts the [Remote
Explorer](#remote-file-explorer)'s listener (`-listen`, `-l` and `-L` still
work). With the **Classic sync** server running it does the one-way sync as
before, by itself; **`.sync5 -legacy`** asks for that sync outright. `.sync5
<PC address>` saves the address the Next dials, the first time and whenever the
PC changes, and then connects straight away; `.sync5 -h` lists every option.

The good news: this is the last piece of software you should ever have to copy
to the card by hand. A `.sync5` of v5.9 or newer can [update itself over the
wire](#keeping-sync5-and-zx-next-remote-up-to-date).

The first time you run it, the Next asks for the IP address of the machine
running the server — the app prints the addresses to pick from in its log
window. Because the Next connects *in* to your PC, your **firewall must allow
inbound connections on TCP port 2048**.

📖 Full setup, IP configuration and building the dot from source: [Installation
→ NextSync](Installation#nextsync--the-sync5-dot-command).

---

## Classic sync

![The Legacy NextSync sub-tab (Classic sync)](images/nextsync-tab-classic.png)

*After **Prepare**: the log lists the IP addresses to type on your Next, warns
that no `syncignore.txt` / `syncpoint.dat` exist yet, and reports how much is
about to be sent. Sync mode and Slow transfer sit below it. (Hostname and IP
addresses redacted; yours appear here.)*

### Quick start

1. Browse the file explorer to the folder you want to sync from.
2. Click **Set current folder as new sync root folder** and confirm. The box
   below now shows your sync root.
3. Pick a **Sync mode** on the right. For your first run choose **Sync once**,
   so the server stops by itself after one sync while you check things work.
4. Click **Prepare Classic NextSync server** and read the log window — it lists
   your PC's IP addresses and flags anything wrong.
5. Click **▶ Start Classic NextSync server**.
6. On the Next, type **`.sync5`** and press Enter.

Files transfer, and the log shows progress. Once the first full sync completes,
a **sync point** file records what was sent, so later runs only transfer what
actually changed.

### The controls

| Control | What it does |
|---|---|
| **File explorer** | Browse your PC. Navigating here does *not* change the sync root — that is a separate, deliberate action. |
| **Sync root box** | Shows the folder that will be synced. You can also type a path straight into it. |
| **Set current folder as new sync root folder** | Appears only while you are browsing somewhere other than the current sync root. Asks for confirmation. |
| **Create / Delete SyncIgnore File** | Manages `syncignore.txt` in the sync root — a list of file patterns to skip. |
| **Delete SyncPoint File** | Deletes `syncpoint.dat`, the record of what has already been sent. Delete it to force a full resend. |

This explorer, its sync root box and its button belong to the Classic sync
sub-tab alone. The Remote Explorer has no such button since 9.7.85: there the
sync root follows the left pane (see [The sync root](#the-sync-root)). The two
sub-tabs keep the sync root in one saved setting, and this one reads it when
the app starts. If you browsed elsewhere in the Remote Explorer, check the sync
root box here before the next Classic sync.

### Sync mode

| Mode | Behaviour |
|---|---|
| **Sync changed files (continuous)** | The default. Keeps listening; sends only new or changed files. |
| **Sync once** | Does a single sync, then stops the server. Best for your first run. |
| **Always sync (send everything)** | Keeps listening and resends every file each time, ignoring the sync point. |

**Slow transfer** reduces the transfer rate. Turn it on if you get ESP or Wi-Fi
errors on a weak connection — it is the equivalent of the `-slow` hint on the dot
command (`-default` and `-fast` are the others).

---

## Remote Explorer

This turns the log area into a two-pane file manager, with your PC on the left
and **the Next's actual SD card on the right**:

```
[ your PC's files ]   ->:   :<-   [ your Next's files ]
```

![The Remote Explorer (NextSync) sub-tab](images/nextsync-tab-remote-explorer.png)

*Before the Next connects: the right-hand pane lists the PC's addresses and what
to type on the Next. Run `.sync5` there and the pane fills with the card's
contents. (Hostname and IP addresses redacted; yours appear here.)*

### Quick start

1. Click the **🗂 Remote Explorer (NextSync)** sub-tab.
2. Click **▶ Start Remote Explorer NextSync server**. A pulsing green indicator
   confirms it is live.
3. On the Next, type **`.sync5`** (a dot older than 5.9.19 needs
   **`.sync5 -listen`**, or its short form **`.sync5 -l`** or **`-L`**; these
   still work).

The right pane fills with the Next's current directory and stays connected until
you stop it.

### The sync root

The folder the left pane shows **is** the sync root. Browse to another folder
(a double-click, **Up**, the drive box, a path typed or picked in the path box)
and the sync root follows. There is nothing to press and no question is asked.
The button **Set current folder as new sync root folder** left this sub-tab in
9.7.85. The Classic sync sub-tab keeps its own explorer, its sync root box and
that button (the app labels that sub-tab **Legacy NextSync**, and shows it only
while **Enable legacy NextSync tab** is ticked in Settings).

Some folders never become the sync root because you walked there:

- the root of a drive;
- your home folder, or a folder above it;
- a system folder (Windows, Program Files).

A Classic sync sends everything under its root, and these hold too much. You
can still browse and transfer there: files go to and come from the folder
shown. The saved sync root stays the last folder that may be one. Nothing is
said. Hover the path box: its tooltip names the folder the sync root stays on.

A first start asks nothing, and neither does a saved sync root that no longer
exists: the app picks a folder by itself and **Start** works straight away. In
the rare case where no folder can be the sync root yet, the Start button reads
*Browse to a folder on the left: it becomes the sync root*.

The path box remembers the folders you type or pick in it, and its right-click
menu has **Remember this folder** for the one you are in. Folders you only walk
through are not remembered.

### What you can do

- **Transfer** — select items and use **`->:`** (PC → Next) or **`:<-`** (Next →
  PC), or drag and drop between the panes. You can drag straight in from your
  operating system's file manager — and, since 9.5.29, straight **out** to it:
  drag files or folders from either pane onto your desktop, a folder window or
  any application that accepts files, and they land there.

  Dragging *out of the Next pane* has to fetch the files over the wire first, so
  the drop may pause while that finishes — on a slow link that pause is the
  transfer happening, not a freeze. Let go and let it work. If a drop ever does
  give up waiting, the download carries on in the background: drag the same
  selection again and it completes instantly from what was already fetched.
- **Navigate** — double-click folders; **Up** and **Refresh** on either pane.
- **Manage** — **New Folder**, **Rename** and **Delete** work on the Next's card
  as well as your PC.
- **Right-click** for more: **Get size**, **Remote Zip** / **Remote Unzip file**,
  and the usual Copy / Cut / Paste / Rename / Delete / Refresh.
- **Copy between two Nexts** *(9.7.61)* — with several Nexts connected, **Copy**
  on one, switch the pane to the other (its session tab, or the machine list)
  and **Paste**: the files are fetched from the first machine to your PC and
  uploaded into the folder shown on the second, since no Next can read
  another's card. Both machines must stay connected until it ends. A **Cut**
  is pasted while its own machine is the one shown.
- **+ Drive** — the Next cannot reliably report which drives exist, so if you
  have storage the app hasn't found, add its drive letter here by hand.

### Ending the session

Any of three ways:

- Click **⏹ Stop NextSync server** in the app.
- Press **BREAK** (Caps Shift + Space) **on the Next** — its equivalent of
  Ctrl-C.
- Click **Disconnect** above the Next pane to send *that* Next away while the
  server keeps listening. It leaves listen mode and closes down: ZX Next Remote
  ends its application, a `.sync5` dot returns to BASIC. The same machine — or
  a different one — can connect again straight away.

Switching to another sub-tab does not end it: the server keeps running in the
background.

**What BREAK interrupts changed in `.sync5` v5.9.3.** Between files it behaves
as it always did: the current transfer finishes, *then* the session ends, so a
batch never leaves a half-written file behind.

*During* a single file being sent **to** the Next — PC → Next, so `->:`, a drag
into the Next pane, or a Classic sync — v5.9.3 and newer also answer BREAK, and
there it does stop the transfer, leaving that one file short on the card. That
is deliberate, and it is the point: on older dots BREAK was only sampled
*between* commands, so a Next stuck inside one long transfer ignored the key
completely and had to be power-cycled. The abort is reported back to the PC like
any other failed put, so the app stops waiting instead of hanging on a transfer
that will never finish.

Whether the *session* also ends depends on how long you hold the keys. The dot
re-checks BREAK the moment the transfer gives up — a few tens of milliseconds
later — so a press held long enough to be noticed mid-file usually ends the
session too: the Next prints `Break - stopping`, `Listen ended`, `Closing..`,
and a `.sync5` dot returns to BASIC. That is not a failure; the app's server is
still listening, so re-run `.sync5` and it reconnects straight away.

Files coming **from** the Next (`:<-`, or dragging out of the Next pane) are
unchanged: the Next is the sender there and does not sample the key mid-item, so
BREAK is only seen once that file or folder finishes.

So: BREAK between files is always safe; BREAK during a file being sent *to* the
Next costs you that file, and usually the session with it; BREAK during a file
coming *from* the Next waits for that file to finish.

**Disconnect is immediate.** Before 9.5.29 the Next could sit on `Closing..`
for twenty seconds or so before coming back. That is fixed on the app side as
well as in the bundled dot, so a Next still running an older `.sync5` closes at
once too — no need to update the dot for this.

### Starting it automatically

Launch the app like this and the Remote Explorer opens with its server already
running, on your saved sync root (none has to be set first: see [The sync
root](#the-sync-root)) — so the Next only has to run `.sync5`:

```bash
python zx-next-unite.py -start-remote-explorer-listener
```

This affects that run only; your saved settings are untouched.

---

## Add `.sync5` to the NextZXOS main menu

The Next-side twin of the trick above: NextZXOS's boot menu is
user-extendable, so the two everyday `.sync5` invocations can live one
keypress away instead of being typed. Add these two lines to
**`/NEXTZXOS/enMenus.cfg`** on the Next's SD card:

```
R_emote Explorer:b .sync5 -l
.S_ync5 -fast:b .sync5 -fast
```

![The two lines to add to /NEXTZXOS/enMenus.cfg](images/sync5-menu-cfg.png)

The part before the `:` is the menu label, with `_` marking the letter that
becomes the highlighted shortcut key; `b ` runs what follows as a command.

- **Remote Explorer** starts `.sync5 -l` directly — the Next connects
  straight into the app's [Remote Explorer](#remote-explorer) listen server.
  With `.sync5` 5.9.19 or later a plain `.sync5` does the same, so the line
  can end in `b .sync5`; `-l` is an older name and still works.
- **.Sync5 -fast** starts `.sync5` with the `-fast` faster-transfer switch.
  Before 5.9.19 that was a classic PC → Next sync. Since 5.9.19 it is the
  listener, which still does the classic sync by itself when the PC runs the
  Classic sync server; end the line in `b .sync5 -legacy -fast` to ask for
  the classic sync outright. (`-fast` works in **both** modes — you can add
  it to the Remote Explorer line too.)

And this is what you get:

![The NextZXOS menu with the two .sync5 entries](images/sync5-menu-result.png)

On recent NextZXOS versions you don't even have to hand-edit the cfg: the
**`/APP/MenuEdit`** application edits these menus with a friendly UI-based
approach.

---

## Keeping .sync5 and ZX Next Remote up to date

Since v9.7.0, the software *on* the Next can be updated over the same wire it
talks through. A connected **`.sync5`** dot (v5.9 or newer) or **ZX Next
Remote** (1.0.3 or newer — the companion `.nex` application from itch.io) can
be swapped for a newer build over its live `-listen` session: no card pulling,
no typing on the Next, and the old build always stays on the card as the way
back.

### When the offer appears

The bar above the Next pane shows what connected — for example **`sync
5.8.0`**. When that build is older than the one the app carries, a green
**Update to x.y.z** link appears right beside it:

```
Next: 1.2 GB free   sync 5.8.0   Update to 5.9.0
```

The link acts on the Next currently shown in the pane. With **several
machines** on the line, right-click a **session tab** instead — its menu
carries the same offer for exactly the machine you clicked (**Update .sync5 on
this Next (5.8.0 → 5.9.0)…**).

For **ZX Next Remote** the offer works the same way, except the new build
comes from your PC rather than from inside the app: the **Check for
ZXNextRemote update on itch.io on startup** toggle in
[Settings](Settings-tab#updates) fetches new builds into `downloads/itchio/`,
and the newest one there is what the link offers to send. No installed build —
no link, and the right-click menu tells you where to fetch one.

Since 9.7.11 there is a **second door** into exactly the same update: the
**🔁 Send via NextSync** button on the ZX Next Remote item in the
[itch.io tab](itch-io-tab#sending-zx-next-remote-to-your-next). Press it while a
Next running ZX Next Remote is on the line and you get this update, not a file
copy.

### Choosing which build to send

*ZX Next Remote only, since 9.7.11.*

Both doors — the session tab's **Update ZX Next Remote on this Next…** and the
itch.io tab's send — now open the same **build picker** listing every version
installed on your PC, newest selected:

```
zxnextremote-1.1.4   (httpbridge + n2n)     <- selected
zxnextremote-1.1.2   (httpbridge + n2n)
zxnextremote-0.9.59  (httpbridge + n2n)
```

That makes a **downgrade** a first-class move: if a new build misbehaves, roll
it back over the wire the same way you pushed it. Picking a version older than —
or the same as — the one running asks for confirmation first, so neither
happens by accident. With a single build installed nothing is asked.

Only packages holding **both** transports are offered, because both `.nex` on
the card are kept on the same version (see below). The `.sync5` dot has no
picker: the app carries exactly one dot build.

### What a click does

0. **ZX Next Remote only:** the package's **other transport `.nex` goes
   first**, into the same folder — both builds on the card are kept on the
   same version — followed by every file and folder its `deploypak.txt` lists
   (menu screens, sprite banks, the manual). Each is checked against a CRC-32
   the Next computes over what actually arrived, and re-sent up to three times
   if it doesn't match. All of this lands **before** anything is staged,
   because the swap in step 4 ends the session and nothing could follow it.
1. The new build is **staged** on the Next's SD card under a temporary name.
2. The staged copy is **verified** — the Next is asked for the CRC-32 of what
   it wrote and it is compared with what was sent (on builds predating that
   op the file is pulled back and byte-compared instead). The swap only goes
   ahead if the copy is intact.
3. The running build is renamed to end in **`.bak`** and the new one takes
   its name.
4. The session ends. A `.sync5` dot simply returns to BASIC — run
   **`.sync5`** again and you are on the new version. **ZX Next Remote**
   instead saves its settings and soft-resets the Next into NextZXOS —
   relaunch the `.nex` from there.

You confirm before anything is sent, and the dialog asks where the running
build lives on the card (`c:/dot` is the dot's convention; for ZX Next Remote
it wants the full path of the `.nex`, which it remembers for next time).

### The safety story

- **The previous build is always kept** — as `sync5.bak` next to the dot, or
  `<name>.nex.bak` next to the `.nex`. For a **`.sync5` dot**, renaming it back
  is the whole revert.

  For **ZX Next Remote** the `.bak` covers **only the `.nex` that was
  swapped**. The sibling transport's `.nex` and every `deploypak.txt` file are
  written **in place, with no backup** (the confirmation dialog says so before
  anything moves), so a bare rename would leave the older build running against
  newer menus and sprite banks. To go back properly, **send the older build
  again** — the picker offers it, and it brings that package's own companions
  with it.
- **A refusal before the swap leaves the running build untouched**, and the
  message says why. For **ZX Next Remote** that is not quite "nothing changed":
  the companions above land *before* the build is staged, so a refusal that
  comes after some of them have gone leaves the previous build running against
  new data files. The verdict names how many were replaced — re-running the
  update sends them all again and puts the card back in step.
- **A failure mid-swap names its recovery** — at worst it is the one rename
  (`sync5.bak` back to `sync5`) in the NextZXOS Browser.
- **ZX Next Remote's OS protection** (on by default over `apps/`, `dot/`,
  `sys/` and friends) refuses swaps inside those protected folders, naming
  the folder. Keep the `.nex` outside them, or toggle protection off in its
  Settings on the Next.
- The update path is **deliberately not exposed over the
  [HTTP bridge](#the-http-bridge)** — only the app and the `nextsync5.py`
  console can drive it.

### The honest gates

The offer only appears when the far side can actually do it, and the
right-click menu spells out which case you are in:

- A **`.sync5` older than v5.9** or a **ZX Next Remote older than 1.0.3**
  predates the self-update handshake. Those need **one hand copy** of a new
  build — card reader, or a wire push plus a rename in the NextZXOS Browser —
  after which they self-update forever. The menu entry says exactly that.
- A far side that reports **no version at all** (a pre-5.8 dot, or an old ZX
  Next Remote — the two cannot be told apart) gets a **Push new .sync5 to
  this Next…** entry instead: the file is pushed and staged, but the swap
  itself only completes if the far side turns out to be a v5.9+ dot.
- A machine whose version simply **isn't known yet** shows a *"switch to this
  Next first"* entry — switching to it asks.
- For the **`.sync5` dot**, a build that is already current gets no offer:
  the app carries one dot and there is nothing to choose.
- For **ZX Next Remote** the entry now appears whenever the connected version
  can be read and a build is installed here — *including* when it is the same
  or newer than yours. That is deliberate: with a picker there is something to
  choose, and re-flashing the running version to repair a bad copy, or dropping
  back to an older one, are both things you might genuinely want. The green
  **Update to x.y.z** link in the top bar is unaffected — it still appears only
  for a genuinely newer build, so it can never advertise a downgrade as an
  upgrade.

### From the console

The same feature is in the standalone `nextsync5.py` server, for people who
prefer a terminal. Start it with `python nextsync5.py -listen`, run `.sync5`
on the Next, then:

**Update a `.sync5` dot:**

```
listen> version
listen> update nextsync/sync/server/dot/syncdev
... update COMPLETE: sync 5.9.0 is on the card ...
```

`version` first is required — the `update` verb is gated on the cached ident.
The default target directory is `c:/dot`; add `force` to push a same-or-older
build.

**Revert a `.sync5` dot** (the previous build is `c:/dot/sync5.bak`; run this
from a live session of the *current* dot):

```
listen> rm c:/dot/sync5.old
listen> release
listen> ren c:/dot/sync5 c:/dot/sync5.old
listen> ren c:/dot/sync5.bak c:/dot/sync5
listen> quit
```

The `rm` clears the parking name — a `FAILED` there just means it did not
exist. `release` frees the running dot's own file; after it only `ren`, `rm`
and `quit` are legal. Then re-run `.sync5` on the Next. If the older
binary is still on your PC, `update <old-file> c:/dot force` does the whole
revert in one line instead.

**Update a ZX Next Remote `.nex`** (the Next in File server mode):

```
listen> version
listen> update zxnextremote-n2n.nex c:/mydir
```

The directory is **required** for ZX Next Remote — it names where the running
`.nex` lives (`c:/dot` is the dot's default only). The staged build's version
is read from a containing `zxnextremote-X.Y.Z` folder name — without one,
plain `update` refuses and `force` pushes anyway. The update ends with the
soft reset into NextZXOS; relaunch the `.nex` there.

**Revert a ZX Next Remote `.nex`:**

```
listen> update <older .nex> c:/mydir force
```

or manually, from a live File-server session:

```
listen> rm c:/mydir/zxnextremote-n2n.nex.old
listen> release
listen> ren c:/mydir/zxnextremote-n2n.nex c:/mydir/zxnextremote-n2n.nex.old
listen> ren c:/mydir/zxnextremote-n2n.nex.bak c:/mydir/zxnextremote-n2n.nex
listen> forceexit
```

`release` is an immediate OK on ZX Next Remote — nothing is held; `forceexit`
is the marked quit: settings saved, soft reset into NextZXOS. The
OS-protection note applies here too: if the `.nex` lives under a protected
root (`apps/`, `dot/`, `sys/`), the renames are refused by name — move it, or
toggle Settings → OS protection on the Next.

---

## Sending files *from* the Next

The Sync4 protocol added the reverse direction. On the Next:

```
.sync5 -send <file or directory>
```

The file or folder is pushed back to your PC, into the sync root. What happens
when the file already exists on your PC is up to you — set **"NextSync — when a
sent file or directory exists locally"** in [Settings](Settings-tab) to
*Prompt* (the default), *Overwrite* or *Ignore*.

## The HTTP bridge

Also in [Settings](Settings-tab): a small web server that republishes a running
Remote Explorer session as plain HTTP routes, so a browser, `curl`, or **another
Next running the `.http` dot command** can drive the connected Next's SD card. It
needs the optional `flask` package.

**The Unite! browser on a Next** *(9.7.81)*. The same bridge answers
[ZX Next Remote and ZX Next Transfer](https://jclauzel.itch.io/zxnextremote)
(1.19.0 or later), whose **U** key opens a browser on the Next's own screen:
it lists what the [Unite! tab](Unite-tab) lists — GetIt, ZXDB, zxArt and, in a
search, your itch.io library while the app is connected to itch.io — with
pictures made for its screen, and downloads an entry straight to the Next's SD
card. No Next has to be connected to NextSync for it: the bridge only has to
be on, and the Next has to know this PC's address and the bridge's port. Since
9.7.82 its **U** key also walks the sources one at a time.

**More for that browser** *(9.7.85, with ZX Next Remote and ZX Next Transfer
1.21.0)*:

- **Facts on the detail view.** The bridge sends each entry's facts as
  labelled lines and the Next prints them beside the picture (`GET /u/item`
  with `p=1`). For a GetIt entry: the author, the file, its size, the
  downloads, the GetIt id, the date, the category and the rating, as stars
  with its score and its votes. The other catalogues show what each knows. A
  fact a catalogue does not give is a line left out.
- **A newer ZX Next Remote, asked by the Next.** Once per run, as its browser
  opens, the Next asks this PC whether a newer build of itself can be had
  (`GET /u/update`). The app answers from the newest ZX Next Remote package it
  holds in `downloads/itchio/` and, when your itch.io API key is set, from
  what itch.io lists. If there is one, the Next asks you Yes or No on its own
  screen and then downloads it like any entry. Nothing is asked on the PC.
  **Check for ZXNextRemote update on itch.io on startup** in
  [Settings](Settings-tab#updates) governs this too: unticked, the Next is
  told there is nothing newer.
- **zxArt's three lists.** With zxArt as its one source, the Next's **T** key
  turns between Productions, By letter and Pictures (`GET /u/list` with
  `src=zxart` and `k=1` or `k=2`). By letter lists the titles that start with
  the text searched, and one letter is enough there.

**Reviews and comments** *(9.7.86, with ZX Next Remote and ZX Next Transfer
1.22.0)*. When a GetIt entry has reviews, or a zxArt one comments, the Next's
detail view shows **Feedback** beside its green Download; **F** opens them on
a screen of their own, the newest first. The bridge sends them as lines ready
to print (`GET /u/feedback`), and `GET /u/item` with `p=1` says whether an
entry has any.

- **GetIt:** who wrote each review, its stars and score out of ten, its date
  and its text. They come from the entry's public details page on zxnext.uk,
  read once per entry, which also gives the rating line of the detail view.
- **zxArt:** each comment with its author and date, replies among them, in
  English (or Spanish when the ZXArt.ee tab is set to Spanish).
- A catalogue that does not answer within four seconds is an entry with no
  feedback: the entry itself is shown all the same.

**Russian on the Next, in Latin letters** *(9.7.88)*. The Next's font has no
Cyrillic letters, and much of zxArt's catalogue is written in Russian: a
description, a title or a comment used to reach the Next as a row of question
marks. The bridge now writes those words in Latin letters before it sends
them - *Экстренная посадка* is read on the Next as *Ekstrennaya posadka*, and
a word in capitals stays in capitals (*НАЖМИ* is *NAZHMI*). The letters
Ukrainian, Belarusian, Serbian and Macedonian add are written the same way,
and so are a few Latin ones the font lacks (ß is *ss*, æ *ae*, ø *o*, ł *l*).
A downloaded file whose name was Cyrillic lands on the card under that name
in Latin letters too (`Igra.tap`, where it used to be `____.tap`). Nothing
changes on the Next itself: any ZX Next Remote or ZX Next Transfer with the
Unite! browser shows it as soon as the PC runs 9.7.88.

**A Next asks for the bearer token** *(9.7.83)*. With **Require bearer token**
on, every machine needs the token. Rather than typing 64 characters on a Next,
open its **Settings → Token → a** (ZX Next Remote and ZX Next Transfer 1.20.0):
the Next asks the app, and **the app asks you**, in a corner of its window:

1. if the protection is off, whether to turn it on now. The token already in
   the Settings field is kept; a new random one is made only when the field is
   empty. Every machine that uses the bridge then needs the token — each can
   ask for it the same way;
2. *"Machine IP address 192.168.1.37 is asking for the bearer token, would you
   like to send it over the network UNENCRYPTED?"*

**Yes** sends the token to that address, where the Next stores it and saves
its settings. **No** — or no answer within a minute — sends nothing, and that
machine is then refused for a minute without a new question. One question is
shown at a time. This is the only request the bridge answers without the
token (`GET /asktoken`), and it never hands the token over by itself: nothing
leaves without your Yes. When a machine is refused for a missing or wrong
token, the NextSync console names its address and says which of the two it
was.

> ⚠️ **This is a LAN-only file server.** Both the `-listen` protocol and the
> HTTP bridge on top of it are unencrypted, and unauthenticated by default —
> anyone who can reach the port can list, download, upload and delete files on
> your Next. Run it only on a network you trust and never expose the port to the
> internet. The **Require bearer token** option in Settings adds a basic gate
> against casual access on a shared LAN.

## The MCP server

Since 9.7.57 an **AI agent** (Claude Code, Claude Desktop, any MCP client) can
run this tab for you through the app's [MCP server](MCP-server): start the
listener, list the seated Nexts, browse, upload and download, and —
`next_deploy` — push a build, have the Next verify it by CRC-32 and run it
through the `autoexec.bas` loop, the whole
[push-to-hardware](https://github.com/jclauzel/ZX-Next-Unite/blob/main/extra/README.md#push-to-hardware-from-vs-code-send-tonextps1--autoexec)
cycle in one call. The agent's traffic rides the same silent commands the HTTP
bridge uses, so the Remote Explorer pane never flickers while it works.

## Troubleshooting

**Nothing happens after I start the server.** Expected — run `.sync5` on the
Next. The PC end only listens.

**The Next can't reach my PC.** Almost always a firewall blocking inbound TCP
**2048**. The log window lists the IP addresses to try.

**ESP or Wi-Fi errors mid-transfer.** Tick **Slow transfer** (or use `-slow` on
the Next).

**`Timer` messages in the console.** Harmless; ignore them.

**The local pane stayed empty for some twenty seconds at start, and again
after each Refresh.** Fixed in 9.7.84. It happened on Windows PCs with a card
reader whose slots are empty: the pane's file list was rooted at the drive
level, where Windows takes about five seconds to answer for each empty slot,
and nothing else was listed meanwhile. The panes no longer touch that level.

**The Next froze mid-transfer — frozen animation, BREAK ignored, and only a
reboot got it back.** Fixed in `.sync5` **v5.9.3** (shipped with 9.7.13); if you
are on an older dot, [update it](#keeping-sync5-and-zx-next-remote-up-to-date)
or copy the new one across by hand.

The dot had one wait that could never end: when it drained its serial port it
restarted the countdown on *every* byte that arrived, so as long as the ESP kept
talking it never came back out. Nothing was broken on the card — the machine was
busy, not crashed — but it stopped polling, stopped animating and could not see
BREAK. It now still drains until the line is quiet, but gives up after a fixed
ceiling.

Two changes make the same situation visible rather than mysterious if it ever
recurs. The **animation ticks on every round**, including failed ones, so a
frozen sprite means genuinely stopped rather than "quietly retrying". And
**BREAK works inside a transfer sent to the Next** (see [Ending the
session](#ending-the-session)), so you can stop a struggling upload without a
power cycle; downloads *from* the Next still only answer BREAK between items.

**A Remote Explorer transfer stalled and Cancel would not take.** Also 9.7.13.
Cancel waits for the file in flight on purpose — a half-written file on the card
is worse than a slow cancel — but it used to wait on a Next that had stopped
answering, which meant forever.

It now stops waiting after about a minute with nothing finishing, and says so.
Read that message carefully: it means the app stopped *waiting*, not that the
transfer was killed. The limit counts **files, not bytes**, so a single large
file that takes longer than a minute will reach it while transferring perfectly
— and nothing is aborted either way. If the Next is still answering, the file
carries on in the background and normally lands whole; refresh the Next pane to
check. A Next that really has died is caught separately, by the server noticing
45 seconds of silence.

*Classic sync is unchanged*: its **Stop** button only takes effect when the Next
asks for the next file, so a Next that stops answering mid-file still leaves it
waiting. Stop the server and restart the sync instead.

**The console mentions retries or restarts.** These lines are new in 9.7.13 and
appear only when a transfer is not going cleanly:

```
Next asked to retry packet 12 (2 so far)
Next restarted the transfer at packet 41 (3 of the 6 it allows before giving up)
put finished with 3 retry/retries and 3 restart(s) over 96 packet(s) - the link is corrupting data, not losing it
```

A **retry** means a packet failed its checksum; a **restart** means the two ends
disagreed about the packet *number*. A healthy transfer prints none of these, so
seeing any at all is worth noting.

The counts are per file and cumulative — they are the app's tally, not the dot's.
The dot gives up after six failures **in a row**, and any packet that arrives
cleanly resets its count to zero, so a file that restarted six times with good
packets in between is nowhere near giving up. Read the numbers as "how rough was
this transfer", not as a countdown. (Retries are also throttled in the console
after the third, then every tenth, so a very noisy link does not bury everything
else; the summary line still reports the true total.)

The usual cause is the link itself: try **Slow transfer** (or `-slow` on the
Next), especially over an ESP at a raised baud rate. The lines also go to the
app's rotating log, so they survive the reboot a wedged Next needs.

**It syncs the wrong folder.** A Classic sync sends the folder in the sync root
box of the Classic sync sub-tab. Browsing that sub-tab's explorer does not
change it: use **Set current folder as new sync root folder** there. Since
9.7.85 the saved sync root also follows the Remote Explorer's left pane, so
after a restart the box can show a folder you browsed to there. Check it before
you start.

**The Remote Explorer no longer has the Set current folder as new sync root
folder button.** Gone in 9.7.85: the folder its left pane shows is the sync
root. See [The sync root](#the-sync-root).

**Everything resends every time.** You are in *Always sync* mode, or
`syncpoint.dat` was deleted.

**No Update link, but I know my dot is old.** The link only appears for
builds that can self-update — see [the honest
gates](#the-honest-gates). A pre-5.9 dot (or pre-1.0.3 ZX Next Remote) needs
one last hand copy; for ZX Next Remote there must also be a newer build in
`downloads/itchio/` to offer.

**Still stuck?** Try Jari Komppa's original command-line `nextsync.py` from the
[nextsync v1.2
release](https://github.com/Threetwosevensixseven/specnext/releases/tag/nextsync_v1.2).
ZX-Next-Unite shares its code base, so if that syncs, this should too.

---

**See also:** [Installation → NextSync](Installation#nextsync--the-sync5-dot-command)
· [HTTP bridge reference](https://github.com/jclauzel/ZX-Next-Unite/blob/main/nextsync/sync/server/HTTP_BRIDGE.md)
· [SD Card Utility tab](SD-Card-Utility-tab) for emulator users.

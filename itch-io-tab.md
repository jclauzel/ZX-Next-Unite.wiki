# The itch.io tab 🌍

> **In one line:** browse the games you already own or have collected on
> itch.io, and install them onto your PC ready for your Next.

Plenty of modern Spectrum Next software is sold or given away on
[itch.io](https://itch.io) — CSpect itself among it. This tab connects to your
own itch.io account so your purchases and collections show up alongside the
other catalogues, and installs them with one click.

> **This tab is optional.** It only appears when the `itch-dl` package is
> installed:
>
> ```bash
> python -m pip install itch-dl
> ```
>
> If you don't see the tab, that's why. You can also hide it deliberately with
> **"Show the itch.io tab"** in [Settings](Settings-tab).

![The itch.io tab](images/itchio-tab.png)

*How the tab looks before you connect: the API key row across the top, and an
empty library below. Paste a key and press **Connect** to fill it.*

## Connecting

The tab needs a personal **API key** — a token that lets it read *your* library.
It is not your password.

1. Click **Get API key…**. Your browser opens
   `https://itch.io/user/settings/api-keys`.
2. Generate a key there and copy it.
3. Paste it into the **itch.io API key** box (it's masked as you type) and click
   **Connect**.

The key is saved in your configuration file and reconnects automatically next
time you start the app. The status line confirms who you're connected as and how
much it found: *"Connected as <name> — 4 collection(s), 27 purchased."*

## Browsing your library

| Control | What it does |
|---|---|
| **Collection:** | Choose what to list. **🛒 Purchased / Owned games** comes first and is the default; your own itch.io collections follow, each with its item count. |
| **Refresh** | Re-fetch from itch.io — use it after buying something new. |
| **Search:** | Filter across your whole library (collections *and* purchases) at once. Autocomplete suggests titles you own. |
| **View:** | **Table** (Title / Author / Type) or **Gallery** (cover-art tiles). |
| **🎮 Retro** | 8-bit pygame rendering (needs `pygame-ce`). |

## Installing

**Double-click** an item to open the full-screen viewer, then:

| Button | What it does |
|---|---|
| **⬇ Install** | Downloads the item via `itch-dl` into `downloads/itchio/`. The button shows **⬇ Installing…** while it works. |
| **📂 Open install folder** | Opens where it landed |
| **🗑 Uninstall** | Deletes the local copy |
| **💾 Send to SD card** | Copy into the disk image open in the [SD Card Utility tab](SD-Card-Utility-tab) |
| **🔁 Send via NextSync** | Send to your Next via the [NextSync tab](NextSync-tab). For **ZX Next Remote** this does something smarter — see below |
| **🌐 Open on website** | Open the item's itch.io page |

**Send to SD card and Send via NextSync need a local copy first.** If you click
one before installing, the status line tells you so — install, then send.

**After installing CSpect** *(9.7.58)* — once a CSpect install or update has
finished, the app asks whether to install its **UARTRS232** plugin into that
CSpect and, if the option is still off, whether to tick **RS232 ESP Emulation
(CSpect)** in Settings. Together they give the emulated Next network access
with no hardware. *Not now* installs nothing, and you can change your mind in
Settings at any time. See
[the UARTRS232 plugin](CSpect-UARTRS232-plugin#when-you-install-or-update-cspect-from-the-itchio-tab).

## Sending ZX Next Remote to your Next

*Since 9.7.11.*

[ZX Next Remote](https://jclauzel.itch.io/zxnextremote) is the one item this tab
treats specially, for two reasons: it is not content but a **program that may be
running on the Next receiving it**, and a build is not one file — it is both
transports' `.nex` plus the menu screens, sprite banks and manual its
`deploypak.txt` lists, which all have to land **together in one folder**.

So **🔁 Send via NextSync** on this item asks two questions and then picks the
right way to deliver it.

**1. Which build?** Every version you have installed is offered, newest
selected:

```
Several ZX Next Remote builds are installed on this PC.
Choose which one to send to the Next
(the newest is selected by default):

  zxnextremote-1.1.4   (httpbridge + n2n)     <- selected
  zxnextremote-1.1.2   (httpbridge + n2n)
  zxnextremote-0.9.59  (httpbridge + n2n)
```

You are free to pick an **older** one — rolling a bad build back over the wire
is exactly as easy as pushing a new one. A downgrade, or re-sending the version
already running, asks for confirmation first so it can't happen by accident.
With only one build installed the question is skipped.

**2. Where does it go?** — asked only when the Next is *not* already running ZX
Next Remote. The default is `c:/home` (the Next shows it as `/HOME`), and the
files land **directly in that folder**: no sub-folders are created and nothing
of your PC's directory layout is copied across.

### If the Next is already running ZX Next Remote

Then this is an **update**, not a copy, and it runs the full
[over-the-wire self-update](NextSync-tab#keeping-sync5-and-zx-next-remote-up-to-date)
— the same machinery as the Remote Explorer's own update link, with the build
*you* chose. In order: the **other transport's `.nex` goes first** (both builds
on the card must stay on the same version), then every `deploypak.txt` file,
each checked against the CRC-32 the Next computes and re-sent up to three times;
only then is the running build staged, verified, swapped, and the Next
soft-reset into NextZXOS.

That order matters and is why a plain copy is not offered here: the swap ends
the session, so nothing can follow it.

### When it refuses

| Situation | What happens |
|---|---|
| No Remote Explorer server running | Refused, with the steps to start one — the destination folder cannot be chosen without a live session |
| Server up, no Next connected yet | Refused; run `.sync5 -listen` (or start ZX Next Remote) and press the button again |
| The Next runs ZX Next Remote **older than 1.0.3** | Refused. That build cannot swap its own `.nex`, and a plain copy would overwrite the file it is running. Copy a build across by hand once — after that it updates itself forever |
| The package is missing the other transport's `.nex` | Refused before anything is sent: a card whose two `.nex` disagree on version is a support call |

A Next running the plain `.sync5` dot is *not* a refusal — it just gets the flat
copy described above.

## itch.io in the Unite! tab

Once a key is set, your itch.io library also feeds the [Unite!](Unite-tab)
multi-search, so your own purchases turn up next to GetIt, ZXDB and zxArt
results. The library is fetched in the background right after connecting, so the
first Unite! search doesn't stall.

## Troubleshooting

**The tab isn't there.** `itch-dl` isn't installed — see the box at the top — or
the tab is switched off in Settings.

**Connect does nothing / reports an error.** The key is wrong, revoked, or the
network is blocked. Generate a fresh key from the itch.io page and paste it
again.

**Install fails.** Some itch.io pages need a manual download (external links,
browser-only builds). The app offers a fallback link in that case — open the page
and download it yourself, then point the app at the file.

**Nothing in my collections.** Check the **Collection:** dropdown — it defaults
to *Purchased / Owned games*, which is a different list from your collections.

---

**See also:** [Installation → CSpect emulator](Installation#cspect-emulator),
which is itself an itch.io download · [Unite! tab](Unite-tab) ·
[Favorites](Favorites-tab)

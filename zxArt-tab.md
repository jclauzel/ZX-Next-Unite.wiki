# The ZXArt.ee tab 🌍

> **In one line:** browse the demoscene — ZX Spectrum demos, chiptune music and
> pixel artwork — from [zxart.ee](https://zxart.ee).

zxArt is the creative side of the Spectrum: demos and intros, tracker music, and
an enormous gallery of pixel art, much of it still being produced today. It is
the most visual of the online tabs, so it is the one where Gallery view really
earns its keep.

For games use [ZXDB](ZXDB-tab); for Next-native software use
[GetIt](GetIt-tab).

![The ZXArt.ee tab](images/zxart-tab.png)

*Over 58,000 productions across 2,938 pages, in 🎮 Retro Gallery mode. Star ratings
appear under each tile, and the **Language:** dropdown sets the catalogue
language.*

> **First visit:** a legal disclaimer appears — ZX-Next-Unite hosts nothing and
> only queries public APIs. Tick *"I agree and understand"* to stop it
> reappearing.

## Quick start

1. Open the tab and click **Latest** to see what the scene has just released.
2. Switch **View:** to **Gallery** — this catalogue is mostly pictures, and the
   grid shows it far better than a table.
3. Double-click anything that catches your eye for the full-screen viewer, then
   use **← / →** to step through the images or let the slideshow run.
4. **Download**, or send it to your SD card image or your Next from the same
   screen.

## Browse modes

The dropdown next to the search box picks what you are looking at:

| Mode | What it shows |
|---|---|
| **Productions** | The default — demos, intros, music and other releases. |
| **By letter** | Alphabetical browsing. A second dropdown appears for `#` and `A`–`Z`. Pick a letter and you get the titles that start with it, in title order, up to 200 on one page. `#` lists the titles that start with a digit. |
| **Pictures** | The pixel-art gallery on its own. **Latest**, **Random** and the search box all work on the pictures here. |

zxArt no longer filters by title on its side, so for **By letter** and for a
search in **Pictures** the app walks zxArt's title list until it reaches your
letter or your text, as a search in **Productions** always has. That is a
series of small requests: expect several seconds, sometimes about ten, with the
tab showing that it is busy meanwhile.

## The search bar

| Control | What it does |
|---|---|
| **Search box** | Search by title, three characters or more: you get the titles that start with what you typed. In **Productions** it searches the productions, in **Pictures** the pictures. Leave it empty to browse the latest. |
| **Latest** | Most recent releases, newest first. |
| **Random** | A random page of the catalogue: productions, or pictures while the mode is **Pictures**. |
| **Page / < Prev / Next >** | Step through result pages. |
| **View:** | **Table** or **Gallery**. Gallery is the better fit here. |
| **🎮 Retro** | 8-bit pygame rendering of the results (needs `pygame-ce`). |
| **Language:** | zxArt's own catalogue language — **English**, **Polish** or **Spanish**. This changes the text zxArt returns, and it is remembered between sessions. |

The status label at the end becomes clickable after a download — click it to
open the folder the files landed in.

## Table view

Six columns: **ID**, **Title**, **Year**, **Author / Group**, **Type** and
**Genre / Compo**. *Group* and *Compo* are demoscene specifics — the crew that
made it, and the competition it was entered in.

Selecting a row loads its preview on the right; the **`<`** and **`>`** arrows
over the preview step through multiple images.

## Right-click on a result

| Action | |
|---|---|
| **Download content** | Save the files to `downloads/` |
| **Send to SD card (image) → …** | Copy into the disk image open in the [SD Card Utility tab](SD-Card-Utility-tab) |
| **Send using NextSync → …** | Download, then start the [NextSync](NextSync-tab) server on that folder |
| **Open on website (zxart.ee)** | Open the entry in your browser |

Every gallery tile also carries a **♡ heart** — click it to keep the item in the
[Favorites tab](Favorites-tab).

## Tips

- Pictures in this catalogue are frequently genuine `SCREEN$` files. The app
  decodes them natively, so what you see in the preview is what the Spectrum
  would show.
- Some tiles animate — those are `.gif` previews, played in the grid as well as
  in the viewer.
- If the grid feels cramped or sparse, change **Gallery items per row** and
  **Gallery image size** in [Settings](Settings-tab).

## Troubleshooting

**Titles look wrong or untranslated.** Check the **Language:** dropdown — the
catalogue text comes from zxArt in whichever language you selected, and not
every entry is translated.

**A download fails.** Turn on **"Perform pre-availability check on Downloads
(ZXDB & zxArt)"** in [Settings](Settings-tab) so links are tested before they
are offered.

**Pictures show a "FILE" tile instead of the picture.** An older version of the
app did this for **Random** in the **Pictures** mode (here, and in the
[Unite! tab](Unite-tab)'s Random while this tab was on **Pictures**), and never
loaded a picture whose address contains a space. Update the app: both load now. A picture you
saved to [Favorites](Favorites-tab) from such a "FILE" tile shows properly
again after the update, with nothing to do.

**Every letter of By letter lists the same titles, or a search in Pictures
returns the whole gallery.** Also an older version of the app: it asked zxArt
to filter by title, which zxArt stopped doing. Update the app.

**By letter, or a search in Pictures, takes several seconds.** Expected: see
[Browse modes](#browse-modes).

---

**See also:** [ZXDB tab](ZXDB-tab) · [GetIt tab](GetIt-tab) · [Unite!
tab](Unite-tab) to search all three at once.

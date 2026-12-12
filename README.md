<h1 align="center">Easy Camera Grid Card (Ltek)</h1>

<p align="center">
  <img src="brand/icon.png" alt="Easy Camera Grid Card" width="128">
</p>

<p align="center">
  <strong>One large live camera, every other camera as a fast snapshot tile</strong><br>
  For wall panels and tablets. Tap a tile and that camera becomes the live one.<br>
  <a href="CHANGELOG.md">Version history</a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=Ltek&repository=easy-camera-grid-card&category=plugin"><img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Open your Home Assistant instance and open this repository in HACS."></a>
</p>

---

![Easy Camera Grid Card (Ltek), landscape](screenshots/01-landscape.png)

## Why

A grid of 13 live streams makes a tablet decode 13 videos at once. This card plays **one** stream (the large
pane) and shows the rest as JPEG snapshots, asked for at the size each tile is drawn. Nothing streams or
refreshes while the card or the page is hidden.

## Features

- **Large live pane** using Home Assistant's own camera player (WebRTC, HLS or MJPEG, whatever the camera offers).
- **Snapshot grid** of all the other cameras, refreshed every 2 seconds by default.
- **Tap to promote:** the tapped camera goes live; the previous one returns to its place in the grid.
- **Landscape and portrait in one card.** Landscape puts the pane left or right, portrait on top or bottom.
  Each has its own pane size, columns and rows. The card follows the screen when the tablet is turned.
- **Per camera or all the same:** snapshot or live tile, refresh interval and fit, each with a card-wide default.
- **Start camera and grid order** are yours to set.
- **Go back** to the start camera after a time without touches (optional).
- **Fits the screen:** `height: fill` sizes the card to the rest of the screen; or give any CSS height.
- A visual editor for every setting.

| Tapped a tile | Portrait |
|---|---|
| ![Patio tapped](screenshots/02-landscape-tapped.png) | ![Portrait](screenshots/03-portrait.png) |

Screenshots use made-up cameras.

## Install

1. Click **Add to HACS** above (or add `https://github.com/Ltek/easy-camera-grid-card` as a custom
   repository, type **Dashboard**), then **Download**.
2. Reload the browser.
3. Add the card **Easy Camera Grid Card (Ltek)** to a dashboard. For a wall panel, put it alone in a
   **Panel** view.

## Configuration

```yaml
type: custom:easy-camera-grid-card
main_camera: camera.front_door     # starts in the large pane (default: the first camera)
cameras:                           # the grid uses this order
  - camera.front_door
  - camera.driveway
  - entity: camera.patio
    name: Back patio
  - entity: camera.garage
    tile_mode: live                # this tile streams instead of snapshots
  - entity: camera.yard
    refresh_seconds: 10            # this snapshot reloads every 10 s
refresh_seconds: 2
reset_after: 120                   # back to main_camera after 2 minutes without a touch
landscape:
  main_position: left
  main_size: 66
  columns: 2
portrait:
  main_position: top
  main_size: 45
  columns: 4
```

| Option | Default | What it does |
|---|---|---|
| `cameras` | (required) | Camera entities, as `camera.x` or `{ entity, name, tile_mode, refresh_seconds, fit }`. The grid uses this order. |
| `main_camera` | first camera | The camera in the large pane when the card starts. |
| `tile_mode` | `snapshot` | Default tile: `snapshot` (JPEG) or `live` (stream). |
| `refresh_seconds` | `2` | Default snapshot refresh, in seconds (0.5 or more). |
| `tile_ratio` | `cell` | The shape of a tile. `cell`: tiles fill the cells the columns and rows make (as before). `16:9`: every tile is 16:9; a camera with another ratio fills its tile (the edges are cropped) unless it has its own `fit`. `native`: each tile has its camera's own ratio and shows the whole picture (a camera you haven't had a picture from yet starts as 16:9). |
| `tile_fit` | `cover` | `cover` fills the tile (crops), `contain` shows the whole picture, `fill` stretches. |
| `show_names` | `true` | Camera name on each tile. |
| `main_fit` | `contain` | Fit of the large pane. |
| `muted` | `true` | Large pane audio off. |
| `show_main_name` | `true` | Name and LIVE badge on the large pane. |
| `reset_after` | `0` | Seconds without a touch before going back to `main_camera`. `0` turns it off. |
| `orientation` | `auto` | `auto` follows the screen; `landscape` or `portrait` fixes it. |
| `height` | `fill` | `fill` = rest of the screen, or a CSS height (`600px`, `70vh`). |
| `gap` | `6` | Space between pane and tiles, in px. |
| `landscape` / `portrait` | see below | `main_position` (`left`/`right`, `top`/`bottom`), `main_size` (% of the card, or `auto`), `columns` (a number, or `auto`), `rows` (`0` = as many as needed). |

Layout defaults: landscape `left`, `60`%, 3 columns; portrait `top`, `45`%, 3 columns; rows `0`.

**Columns `auto`** picks the number of columns that makes the tiles biggest for the room the grid has (and
works it out again when the screen turns). With `tile_ratio: 16:9` or `native` the tiles keep their shape, so
`auto` fits all of them and centres the grid; a set number of `rows` then only decides the columns. With
fixed columns and a tile ratio, the tiles keep their shape and the grid scrolls when they don't all fit.

```yaml
tile_ratio: 16:9        # or: native
landscape:
  columns: auto
```

**Large pane size `auto`** (`main_size: auto`) gives the grid only the room its tiles need and the large pane
everything else, so there is no empty band around the grid on any screen. In portrait the grid is as tall as
its rows (the tiles' width comes from the card's width); in landscape it is as wide as its columns (the tiles'
height comes from the card's height). A row is as tall as its tallest tile. The pane is never smaller than
20% or bigger than 90% of the card; if the tiles need more than that leaves, the grid scrolls.

```yaml
tile_ratio: native
portrait:
  main_size: auto
  columns: auto
```

### Fitting a 16:10 tablet

With the default `tile_ratio: cell`, tiles fill their part of the card, so their shape comes from the columns and rows (or use `tile_ratio: 16:9` with `columns: auto`). For 12 tiles in
landscape, `columns: 2` with `main_size: 66` gives tiles close to 16:9, so `cover` crops very little.

## Good to know

- Snapshots come from Home Assistant's `/api/camera_proxy`, at the size the tile is drawn. Each tile waits
  for its picture before asking for the next one, so a slow camera never piles up requests.
- The large pane needs a camera that Home Assistant can stream. If it can't, the pane keeps showing the
  last snapshot.

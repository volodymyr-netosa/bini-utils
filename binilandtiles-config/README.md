# BiniLand Tiles

A standalone, offline editor for the BiniLand lobby tile grid.

Open **`index.html`** in any browser — no server, no build step, no network. The
left pane previews the grid exactly as the app lays it out; the right pane is a
live JSON editor that stays in sync both ways.

- **Reorder:** drag a tile — a short tile drops into the exact cell you point at,
  a tall (1×2) tile snaps to a column boundary. The other tiles glide out of the way.
- **Add tiles / cross-promo:** drag from the palette strip at the top.
- **Per-tile:** hover for NewLabel (N), Lock (L) and remove (✕); tiles with two
  size variants also get a 1×1 / 1×2 toggle.
- **Copy JSON** to paste the result back into the remote config.

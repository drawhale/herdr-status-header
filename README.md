# herdr-status-header

A [Herdr](https://herdr.dev) layout that shows each agent's status on its pane
header: a colored label at the right edge and a colored line along the
header's bottom edge.

![preview](preview.png)

| Status | Label | Extra |
|---|---|---|
| `working` | working | spinner |
| `blocked` | blocked | |
| `done` | done | |
| `idle` | idle | |

Panes without an agent status (a plain shell) show neither. Colors come from
your theme's `working`, `blocked`, `done` and `idle` colors.

`done` only appears when an agent finishes while you aren't looking at it
(for example in another tab). Herdr turns it into `idle` once you look.

## Install

Ask the agent running inside Herdr:

> Add the layout herdr.dev/layouts/drawhale/herdr-status-header

Or copy the files into your Herdr home (`~/.config/herdr-app`):

```sh
git clone https://github.com/drawhale/herdr-status-header
cp herdr-status-header/layouts/main-status.json ~/.config/herdr-app/layouts/
cp -R herdr-status-header/mods/status-pane ~/.config/herdr-app/mods/
herdr-app check ~/.config/herdr-app/mods/status-pane
herdr-app do layout.switch '{"name":"main-status"}'
```

Don't overwrite a `main-status` layout or `status-pane` mod you already have;
rename the new one instead.

Switch back to the default layout with `ctrl-shift-l`, or
`herdr-app do layout.switch '{"name":"main"}'`. Delete the two copied paths
to remove it.

## Customize

In `mods/status-pane/main.js`:

- `LABEL` sets the word shown for each status.
- `border_b(2)` sets the thickness of the bottom line.

Changes apply as soon as you save.

## Compatibility

Built on Herdr 0.1.20. `layouts/main-status.json` is a copy of that version's
`main` layout with one change: the pane header uses `status-pane` instead of
`sheet-pane`. On a newer Herdr, the rest of the window stays at 0.1.20.
To keep it current, rebuild it from [RECIPE.md](RECIPE.md): clone your own
`main` and `sheet-pane`, then make the same changes.

The pane border itself can't change color per status, because Herdr applies
one pane frame style to every pane. That's why the line is drawn on the header.

The mod runs no programs, uses no network and reads no files outside its own
folder.

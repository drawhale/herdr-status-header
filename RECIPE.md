# Status pane header

Herdr's default window, except every pane header ends with the agent's status
as a colored word, using Herdr's own status names (working, blocked,
done, idle), and a colored line along
the header's bottom edge, so a glance at a split tab tells which agent is
busy, which needs you and which is free.

![Status pane header](preview.png)

## What you see

- The whole window is Herdr's `main` layout (spaces sidebar, tab bar, Files
  and Changes panels, pane frames), unchanged.
- Each pane header (32px, at the top of the pane) shows, left to right: the
  program icon, the pane name, the folder and git branch, then at the right
  edge the status.
- The status is a pill: 18px high, 6px side padding, 5px radius, 10.5px
  semibold text in the status color on that color at alpha `26`.
- While the agent works, a 12px spinner turns (900ms per turn) to the left of
  the pill, in the same color.
- A 2px line in the status color runs along the header's bottom edge, where
  it meets the terminal.
- Colors are the theme's own: `working`, `blocked`, `done`, `idle` (falling
  back to `dim`). They are taken from `theme()` directly, so they stay
  colored when the header paints the program's background.

## How it behaves

| Agent status | Word | Spinner | Bottom line |
|---|---|---|---|
| `working` | working | yes | `working` color |
| `blocked` | blocked | no | `blocked` color |
| `done` | done | no | `done` color |
| `idle` | idle | no | `idle` color |
| no status (a shell, a program that reports none) | — | no | none |

- `done` only shows for an agent that finished while you weren't looking;
  Herdr turns it into `idle` once you look at it.
- Hovering a header shows split right, split down, zoom and close buttons;
  clicking the header focuses the pane; a zoomed pane shows a
  "Zoomed · N panes" chip that unzooms on click. All as in the shipped
  `sheet-pane`.

## Built from

- `layouts/main-status.json`: `layout.clone {name: "main", as: "main-status"}`
  of Herdr 0.1.20's `main`, with one change: the tab block's
  `pane.header.content.mod` is `status-pane` instead of `sheet-pane`
  (`height: 32`, `program_background: true` kept).
- `mods/status-pane/`: `mod.clone {name: "sheet-pane", as: "status-pane"}`,
  then in `main.js`:
  - a `LABEL` map `{ working: "working", blocked: "blocked", done: "done", idle: "idle" }`
    (Herdr's status names as they are);
  - on the header's root `h_flex`, `.when(Boolean(LABEL[st]), el => el.border_b(2).border_color(base[st] ?? base.dim))`;
  - the shipped working spinner / "Needs you" badge / done dot replaced by
    the spinner (working only, colored `base.working`) followed by the pill.
  - `base` is `theme()`; `st` is `panes()`' `status` for this pane.
- Shipped mods used by the layout: `sheet-side`, `sheet-tabs`, `files`,
  `changes`; assets `mods/pane/*.svg` and `mods/workspace-chrome/spinner.svg`.
- `herdr` functions: `panes`, `props`, `run`, `theme`, `home`. Commands:
  `pane.focus`, `pane.split`, `pane.zoom`, `pane.close`. No programs, no
  network, no files outside the mod.

## Watch out

- The layout is a copy of 0.1.20's `main`. On a newer Herdr, rebuild it
  instead: clone your own `main`, clone your own `sheet-pane`, and make the
  changes above, so the rest of the window stays current.
- Don't take colors from the `programInk` theme the header uses on program
  backgrounds: it sets `working`, `blocked` and `done` to the foreground, so
  every status turns white.
- A header mod can only draw inside its header row. The pane's own border
  can't change per status (pane frame `border` and `focus` apply to every
  pane), which is why the line sits on the header.

## Done when

- `herdr-app check mods/status-pane` passes.
- `layout.switch {name: "main-status"}` shows Herdr's usual window with the
  new headers.
- An agent pane at work shows the spinner, a yellow-ish "working" pill and
  a line of the same color; an idle agent shows a dim "idle" pill and line; a
  plain shell pane shows neither.
- An agent that asks for permission shows "blocked" in the `blocked` color.
- An agent that finishes in a tab you are not on shows "done" there until you
  open that tab.

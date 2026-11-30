# Visual identity

## What it is for

RockFace can show its windows in its own identity or in the identity of the institution an edition was built for:
the institution's logo at the top of every program, its colours on the tabs, icons, buttons and selections, the name
of the edition in the status bar, and the logos of RockFace and its seven programs in the edition's colours. The
functions, the projects and the files are the same in every identity.

## Before you start

* The institution's identity is in the installers of its edition only. Where it is not installed, the choice below
  does not appear and the programs keep RockFace's identity.

## Step by step

1. In RockFace Petro: **View → Visual identity**, then the identity you want.
2. Every open program (Petro, Atlas, Explorer, Lab, MC) changes at once; the choice is kept for the next start.
3. **View → Dark theme** still works in either identity; the header with the logo stays white, the ground the logo
   is drawn for.

## Options

| Where | What it changes |
|---|---|
| **View → Visual identity** (setting `brand`) | The identity of the programs on this computer. |
| Environment variable `ROCKFACE_BRAND` | The identity for one session, when no choice was made in the program. |
| The installer of an edition | The identity the programs start with. |

## How it works

An edition's installer carries its logo and names its identity as the default. The identity sets the palette of the
interface (a white window, the institution's colours for actions, the active tab and the selection, with text kept at
a contrast of 4.5:1 or more) and puts a header above the ribbon or the tool bars: the logo on the left, the program
and the open project on the right, and a thin band in the institution's colours. Each identity has its own set of
logos: the window and taskbar icons, the logo of the start page, the buttons that open the programs and the
installer's shortcuts.

## From a script

```python
print(rf.visual_identity())        # {'current': ..., 'available': [...], 'name': ..., 'edition': ..., 'logos': ...}
rf.set_visual_identity("scivelyx") # RockFace's own identity from the next start
rf.logo("atlas", 256)              # the file of Atlas's logo in the current identity (a 256-px PNG)
rf.logo("mc", identity="scivelyx")   # the MC logo in RockFace's own identity
```

## Limits and common problems

* The identity is not offered: this installation does not carry it; install the edition that does.
* Pictures exported by the programs (figures, reports) keep their own styles; the identity changes the windows only.

## Coverage

O12 (the visual identity of an edition).

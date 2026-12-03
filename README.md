# Showroom

Scan a wall and style the room on it — wallpaper, furniture, decor — at real
size, before you buy any of it.

**Live:** https://shivanshnigam123-ai.github.io/showroom/

Built for Android (WebXR + ARCore). Open in Chrome on an Android phone with
Google Play Services for AR installed.

## The flow

Point at a wall and lock it, then point at the floor below and lock that too.
Wallpaper unrolls down the wall and a full styled room drops in at real scale.
If the wall won't detect — plain white walls often don't — tap the spot where
the floor meets the wall instead and the app works the wall out from there.

## What's in it

- **4 style presets** — Jaipur Modern, Japandi Calm, Mid-century Den,
  Goa Verandah. Each is a wallpaper plus the pieces that belong with it.
- **8 wallpapers** — block print, limewash, jharokha arches, cane weave,
  terrazzo, pinstripe, indigo. All drawn in code as tiling canvas textures.
- **9 furniture pieces and 6 wall pieces**, modelled in code at real size,
  each with colour and material options.
- Tap any piece to **move, turn, recolour, swap or remove** it.
- A running total in rupees, including wallpaper priced by the square metre.
- A **3D preview** mode so the whole thing works on a laptop too.

## Fit

Plane tracking gets walls wrong often enough that a scan-only app is a dead end —
a plain painted wall gives the camera nothing to lock onto, and the room lands at
the wrong angle. The **Fit** tab draws a white outline of where the app thinks the
wall and floor are, and lets you nudge the whole room onto the real one: turn in
3° steps, slide along the wall, move it closer or further, and raise or lower the
floor. Reset returns to what the scan found rather than to zero, so you can
experiment without losing the tracking.

## Design

Shares a system with [Cabin Fit](https://github.com/shivanshnigam123-ai/cabin-fit):
Poppins, 12px radius, one primary action per screen at 60px, green reserved for
done. The accent is dropped to ink here — a coloured UI would compete with the
wallpapers and fabrics you are trying to judge. Surfaces over the camera get a
fixed dark variant so they stay legible against any room.

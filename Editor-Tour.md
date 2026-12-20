# 2 · Editor tour

[← Getting started](Getting-Started) · [Guide](Home) · Next: [Scene & layers →](Scene-and-Layers)

Tap a project on the home screen to open it in the editor.

![Editor overview](img/overview-editor.png)

## The three areas

1. **Top bar**: back to the home screen, undo / redo, snapshot, export, settings.
2. **Preview**: the animation, playing. It draws exactly what the export will contain.
   Below it are **play / pause**, the **frame bar** (drag it to any frame) and the frame counter.
3. **Panel**: the tabs at the bottom. The selected element is edited here.

## Top bar

| Button | Tap |
|---|---|
| ← | Back to the home screen. The project saves itself after every change. |
| ↶ ↷ | Undo / redo. Every change is one step. |
| 📷 | Save the current frame as a picture. |
| 💾 | Save the animation as GIF, WebP or video (see [Export](Export)). |
| ⚙ | Settings (the same as on the home screen). |

## Buttons on the preview

**Left: transform tools.** *Free, Move, Rotate, Scale.* Tap one, then drag on the preview to
change the selected element. Tap the lit tool again to stop.

**Right: view buttons.** Several of them have the purple mark: hold them for a menu.

<img src="img/purple-hat.png" width="450">

| Button | Tap | Hold |
|---|---|---|
| Solo (frame) | Show only the selected element | |
| Lock | Unlock the view to zoom and pan the preview | |
| Eye | Helper drawings on / off | Choose which helpers show (bones, anchors, paths, selection frame…) and hide single elements in the preview |
| Bolt | Performance mode: heavy effects are skipped in the preview (never in the export) | Performance mode, performance overlay, layer pre-merging, exact distortions |
| Checker | Preview background (checker, chat colors, green, custom…) | |

<img src="screens/editor-eye-menu.jpg" width="230"> <img src="screens/editor-perf-menu.jpg" width="230"> <img src="screens/editor-background.jpg" width="230">

The preview background is only for viewing. The exported GIF stays transparent, or uses the
background set in the Output tab.

## The tabs

| Tab | What it is for |
|---|---|
| **Layers** | The scene: add, nest and order elements; depth; timeline; frame debugger. [Page 3](Scene-and-Layers) |
| **Element** | Position, size, rotation, opacity and the element's own settings (text, shape, particles…). [Page 4](Placing-and-Motion) |
| **Motion** | The motion stack of the selected element. [Page 4](Placing-and-Motion) |
| **Bones** | Only shown when the element has bones: floppy physics. [Page 4](Placing-and-Motion) |
| **FX** | The effect stack. [Page 5](Effects-and-Nodes) |
| **Resources** | Media, anchors, inputs and prefabs. [Page 6](Reuse) |
| **Output** | Size, frames, frame rate, colors. [Page 7](Export) |

On most tabs a **small hierarchy** sits at the left edge of the panel: tap an entry to edit
that element without going back to Layers. The green **+** under it adds a new element.

Next: [Scene & layers →](Scene-and-Layers)

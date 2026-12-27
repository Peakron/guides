# Edit and export a funscript in Peakron Studio

Open a generated or imported funscript in Studio. Adjust its nodes, timing or range while previewing the video, then save or export the version you want.

![Studio with video preview, node tools and script tracks](images/studio.webp)

## Before you edit

1. In Library, select a video, open **Details** and click **Edit** under Script. Confirm the title, video and script.
2. Check the active axis, such as **L0 Stroke** or **R0 Twist**.
3. Select the nodes you want to change, then check the tool's scope. Some tools affect the entire track when nothing is selected.

> A node's position, from 0 to 100, is a motion coordinate. Position 1 and Position 2 in Mix are pose categories.

## Choose an editing task

| What you want to do | Tools | Guide |
|---|---|---|
| Select a range, or add and move nodes | Select by time, Add node, Snap, Zoom | [Select and edit nodes](https://peakron.net/tutorials/edit-script-nodes) |
| Change the range or reverse the direction | Motion, Map, Fit, Clamp, Invert | [Motion range and direction](https://peakron.net/tutorials/adjust-script-range) |
| Reduce small fluctuations and speed spikes | Smooth, Speed check, Speed limit | [Smoothing and speed fixes](https://peakron.net/tutorials/smooth-script-motion) |
| Move actions earlier or later, or repeat a section | Phase Shift, Repeat, Timeline length | [Shift, repeat, and trim](https://peakron.net/tutorials/retime-script-actions) |
| Compare or restore an earlier version | History, Compare, Apply version | [Compare and manage versions](https://peakron.net/tutorials/manage-script-versions) |
| Start from scratch or export a file | New script, Save, Export | [Create, save, and export](https://peakron.net/tutorials/create-export-sync-scripts) |
| Change key bindings | Shortcuts, Reset defaults | [Editor shortcuts](https://peakron.net/tutorials/editor-shortcuts) |

**Is the timing already right?** Use **Motion** on the main stroke to adjust the range or limit fast movements without moving points along the timeline.

## Review your changes

1. Apply a preview you want to keep, or cancel it. Use **Undo** to reverse an applied edit where available.
2. Wait for **Saved** after editing an active track. A copy from History also needs **Apply version**.
3. Replay the matching video section to check motion and timing.
4. Export when you need a `.funscript` file outside Peakron.

---

**Next:** [Check video and script sync](play-video-with-script.md)

[View this guide on peakron.net](https://peakron.net/tutorials/edit-export-script)

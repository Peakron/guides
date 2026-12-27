# Sync video and motion in the Peakron funscript player

Open a video and its linked script in Peakron’s funscript player. Compare the motion curve with the footage and correct the timing if it's off. You can do all of this before connecting a device.

> **Before you start:** open a Library video that has a script. If it doesn't have one, [generate a script](generate-first-script.md) or [link an existing funscript](match-manage-scripts.md).

## 1. Open Play with script

1. Open **Library → Videos** and find the video.
2. Click **Play with script** and confirm that the correct video opens.
3. Check the loaded tracks in Preview, such as **L0 Stroke**.
4. Wait for the video, timeline and curve to load before playing.

![Player with video, script curve and device controls](images/player-device-controls.webp)

## 2. Check the timing

1. Use **Play**, **Pause** and **Replay** to control playback.
2. Use **Back 5 seconds** and **Forward 5 seconds**, or seek on the timeline.
3. Choose a **Playback speed** from 0.5× to 2×.
4. Open **Keyboard shortcuts** to see the current shortcuts.

Changing playback speed doesn't change the saved script. Some devices that use native script playback don't support speed changes.

**Check:** after seeking, the video and curve show the same moment.

## 3. Play a collection

1. Open the collection and check its videos and active filters.
2. Click **Play all** to follow the list order, or **Shuffle** for random order.
3. Use **Previous video** and **Next video**, or open **Queue** and choose a title.
4. To resume later, use **Continue watching**.

If a video won't open, use **Retry video** or **Skip video**. For a moved file, see [Recover files and Library](https://peakron.net/tutorials/recover-library-files).

## 4. Fix the sync offset

1. Select the primary L0 curve and click **Calibrate** beside the script timeline. Playback pauses first.
2. Enter an **Offset** from −2000 to +2000 ms. Start with a small change.
3. A positive value delays the script. A negative value plays it earlier.
4. Click **Apply**, then replay the section and check that the setting shows **Saved**.

The offset moves the whole script during playback. To change the saved node times, use [Shift, repeat, and trim](https://peakron.net/tutorials/retime-script-actions) in the editor.

## 5. Turn on device output

1. Open the device controls and select a saved device.
2. Check its connection, axis mappings and output settings, then turn on **Device output**.
3. Play a short section and check the video, curve and physical response.
4. Use the stop control to stop output. Pause playback before changing devices.

New device? [Connect it first](connect-device.md).

---

**Next:** [Edit the funscript](edit-export-script.md)

[View this guide on peakron.net](https://peakron.net/tutorials/play-video-with-script)

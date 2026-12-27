# Generate a funscript from a 2D or VR video with Peakron

Use Peakron’s AI funscript generator to create a single stroke track or a 6-axis script. Choose Local or Cloud processing, then check the motion beside the video. Generation requires sign-in, internet access and [credits](https://peakron.net/plans).

**On this page:** [Import](#1-add-a-video-to-library) · [Settings](#3-choose-generation-settings) · [Models](#4-prepare-local-models) · [Generate](#5-start-generation) · [Check the result](#7-check-the-result) · [Regenerate](#regenerate-a-script) · [Add axes](#add-axes-to-an-existing-script) · [Batch](#generate-scripts-in-a-batch) · [Troubleshooting](#troubleshooting)

> **Before you start:** [Download Peakron](https://peakron.net/downloads?utm_source=github&utm_medium=referral&utm_campaign=peakron_desktop&utm_content=generator) and choose a video that opens on your computer. Already have a `.funscript`? [Import and link it](match-manage-scripts.md) instead.

## 1. Add a video to Library

1. Open **Library → Videos**.
2. Click **Import → Import videos** and select the video.
3. Review new, duplicate and failed imports. Choose collections or tags if needed, then click **Done**.
4. Find the imported video and check that its thumbnail and duration have loaded.

![Import options: From folder, Import videos and Import script](images/import-options.webp)

**Check:** a video without a script shows **No script** and a **Generate** button.

To start from a web page, use **Web link** and follow [Start from a website link](https://peakron.net/tutorials/generate-funscript-from-link).

![Generate a script from a web link](images/generate-web-link.webp)

## 2. Open generation settings

1. On the video card, click **Generate**, or open Details and click **Generate script**. For a video that already has a script, open **Generation options**.
2. Check the title, thumbnail and duration at the top of the panel. If the original file is unavailable, use **Locate original**.
3. Review **Output**, **Processing**, **Motion style and limits** and the **VR** setting.

## 3. Choose generation settings

For a first run, choose **Single-axis**, leave **VR** on **Auto**, and review processing, motion style and limits.

### Output and processing

| Combination | What happens | What you need |
|---|---|---|
| Single-axis + Local | Keeps the video on this computer and sends features online to generate the primary curve. | An available local model, and an eligible computer and account |
| Single-axis + Cloud | Uploads a silent video copy to generate the primary curve online. | A readable video within the duration limit and a working upload connection |
| Multi-axis + Local | Generates the primary curve using local and online processing. Analyzes secondary axes on this computer. | The primary model and the multi-axis components |
| Multi-axis + Cloud | Uploads a silent video copy. The primary curve arrives first, then the secondary axes. | The same as Single-axis + Cloud |

> **Local generation still needs an internet connection.** The original video stays on your computer, but analysis features are sent online. Stay signed in and connected.

If you see **Could not check local generation**, use **Retry capability check**.

### Motion style

For a multi-axis script, the motion style affects only the primary stroke, **L0**.

| If you want to… | Choose | Result |
|---|---|---|
| See the original motion first | Exact | Detected motion stays as it is, before range and speed limits |
| Keep the beat with less travel | Gentle | Shorter strokes with the original timing |
| Make movements more pronounced | Intense | Longer strokes where range and speed allow |

### Motion limits

![Gentle motion style with a 300 pos/s speed limit and a 10–90 stroke range](images/motion-limits.webp)

1. Open **Motion limits** and set **Stroke range** to the part of the 0–100 position scale you want to use.
2. Turn on **Speed limit** to cap how quickly positions change. A lower cap can shorten fast strokes.
3. Check the summary before submitting. **Reset** restores Exact, 0–100 and speed limiting off.

### VR

| Option | What it does |
|---|---|
| Auto (default) | Detects whether the video is VR |
| On | Processes it as VR video |
| Off | Processes it as standard video |

## 4. Prepare local models

Skip this step for Cloud generation.

1. Click the **Local model** indicator at the bottom of the window to see progress. Models may download in the background before you generate.
2. Use **Pause** and **Resume** to control a download.
3. If a download fails, read the details and click **Retry**. For a disk space or system issue, fix it and click **Check again**.
4. When the model is ready, return to generation settings and check Local.

Models are reused across videos. On a supported Mac, Peakron may also prepare the Neural Engine. If the app says GPU processing is available, you can choose **Generate now** instead of waiting.

## 5. Start generation

1. Confirm the video, output axes, processing, motion style, limits and VR setting.
2. Click the generation button at the bottom. Its label matches the operation.

| Button | What it does |
|---|---|
| Generate stroke | Creates a primary curve for one video |
| Generate stroke + multi-axis | Creates a primary curve and additional axes |
| Regenerate stroke | Creates a new version for a video that already has a script |
| Add multi-axis | Analyzes additional axes from an existing primary curve |
| Generate N scripts | Submits a task for each listed video |

If the button is disabled, resolve the account, component or duration message first.

## 6. Track progress

1. Open **Tasks** and find the video's task.
2. Follow the download, preparation, upload and generation stages. The primary curve and secondary axes may finish separately.
3. When the task finishes, check the video's tracks and versions.

If you see **Stroke ready · Six-axis failed**, the primary curve is still usable and the secondary axes are not charged.

**Queued after the current task** means the same video already has a task. Submitting again adds more work, so check Tasks first.

## 7. Check the result

1. On the video card, click **Play with script**.
2. Play a short section and check that the video and curve move together. Then seek to other points.
3. To change the curve, click **Edit** and confirm the linked script and active version.

Peakron also creates Position data, which labels footage by pose so you can choose categories in Mix and Music Video.

## Regenerate a script

1. Open the video's **Generation options** and choose **Regenerate stroke**.
2. Read **Replaces stroke · History kept**, then review every setting again.
3. When the task finishes, open **History** in the editor to check the active result and older versions.

> Save any edits you want to keep before regenerating.

## Add axes to an existing script

This local workflow handles one video at a time. The script needs an enabled L0 track with at least one second of motion and no unsaved edits.

1. Under **Generation options**, select **Add multi-axis**.
2. Under **Stroke source**, choose a script and confirm its current version.
3. To analyze only a section, turn on **Selected range** and enter **From (s)** and **To (s)**. One analysis can cover 1 second to 3 hours.
4. Check **Stroke and manual tracks kept**, then click **Add multi-axis**.

Your primary curve stays as it is. Manual, imported and disabled tracks are protected.

## Generate scripts in a batch

1. Select videos in Library and click **Generate scripts**.
2. Check each video's duration and VR setting.
3. Choose shared output, processing, motion style and limits.
4. Confirm the video count on the button, then start.

A batch can contain up to 100 videos. Each video can be up to 60 minutes long.

## Troubleshooting

| What you see | What to do |
|---|---|
| Original missing | Use **Locate original** to find the video. |
| Reading duration… | Wait for the duration to load. |
| The generation button is unavailable | Review the account, local capability and duration messages. Videos must be 60 minutes or shorter. |
| Model paused or failed | Open **Local model**, read the reason, then use **Resume**, **Retry** or **Check again**. |
| The task completed but no curve appears | Check the video's linked script and version. Another imported script may be selected. |

---

**Next:** [Play the funscript in sync with the video](play-video-with-script.md)

[View this guide on peakron.net](https://peakron.net/tutorials/generate-first-script)

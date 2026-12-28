# Peakron FAQ · Funscript generation, editing and playback

## Getting started

### Can I try Peakron without a device?

Yes. [Download Peakron](https://peakron.net/downloads?utm_source=github&utm_medium=referral&utm_campaign=peakron_desktop&utm_content=faq), open a video and [link an existing script](match-manage-scripts.md) or [generate one](generate-first-script.md). Choose **Play with script** to preview the motion curve alongside the video. You can connect hardware later.

### Is there a free plan?

Yes. Peakron offers a free plan with credits. Generation requires an internet connection, a signed-in account and credits. You must be 18 or older to create an account. [See current plans and limits](https://peakron.net/plans).

### What is a funscript file?

A `.funscript` file records positions and timestamps for synchronized motion. Open it with its matching video in Peakron to preview the motion or send it to a compatible device. You can generate one from video or import an existing file. [Learn how to play a funscript](play-video-with-script.md).

### How do I install Peakron?

Go to [Downloads](https://peakron.net/downloads) and choose the installer for your operating system and processor.

### Does generation happen on the website?

No. Generate scripts in the Peakron desktop app. The website provides downloads, guides and account access.

## Script generation

### Can Peakron automatically generate a funscript from a video?

Yes. [Import a 2D or VR video](generate-first-script.md), click **Generate** and choose **Single-axis** or **Multi-axis**. Select **Local** or **Cloud** and start generation. Peakron creates the motion curves for you. You can then [edit the timing and range](edit-export-script.md) or [preview the script with the video](play-video-with-script.md).

### What makes Peakron's video-to-funscript generation different?

Peakron uses models trained in-house instead of relying on traditional optical-flow and motion-tracking methods. We annotate our own training data, with particular attention to occluded scenes and subtle movements. The models use the context of the video to infer script actions, including when movement is subtle or obscured.

### Can I generate a funscript without uploading my video?

Yes. On an eligible computer, choose [Local AI processing](https://peakron.net/features/local-generation). Local models analyze the video on your computer. Peakron sends extracted features online to generate the main stroke and analyzes the additional axes locally. You still need to sign in, connect to the internet and use credits. [Prepare local models](generate-first-script.md#4-prepare-local-models).

### What are the six axes in a multi-axis funscript?

Peakron uses stroke (L0), surge (L1), sway (L2), twist (R0), roll (R1) and pitch (R2). Single-axis generation produces the stroke alone. [Multi-axis generation](https://peakron.net/features/multi-axis) adds the other five tracks. Check [device outputs](connect-device.md#3-check-the-output-settings) to see which axes your setup can play.

### Can I add motion axes without replacing the original stroke?

Yes. Choose **Add multi-axis** for a scripted video. You can limit the analysis to a selected time range and keep the existing stroke curve. [See how](generate-first-script.md#add-axes-to-an-existing-script).

### How do I generate a funscript from a VR video?

Import the video and select **Generate**. Leave **VR** on **Auto** or switch it to **On** if Peakron reads the clip as 2D. Select single-axis or multi-axis output separately. You can review the result on desktop. [See the VR guide](https://peakron.net/features/vr).

### Can I generate funscripts for a folder of videos?

Yes. Use **Import → From folder**, select the imported videos in Library and choose **Generate scripts**. Check each video's VR setting before starting the [batch](generate-first-script.md#generate-scripts-in-a-batch).

### Can I keep multiple versions of a funscript?

Yes. Open **History** on an axis to name versions, protect them from automatic cleanup and compare them with the active curve. [Manage funscript versions](https://peakron.net/tutorials/manage-script-versions).

### Can I make a funscript from a website link?

Yes, for supported pages. Use Browser to choose the video and where to save it. Peakron downloads a local copy before it generates the script. [Start from a website link](https://peakron.net/tutorials/generate-funscript-from-link).

### Does Gentle slow the video down?

No. Gentle shortens strokes and keeps their timing. Use **Speed limit** to cap how quickly script positions change.

### Can I fix one part without generating again?

Yes. Select consecutive points on L0, open **Motion** and compare the preview. The rest of the track stays in place when the scope is the selection. [Edit a funscript](edit-export-script.md).

## Mix and Music Video

### What do I need to create a Mix?

Library videos that have scripts. Choose the poses and pace you like, then arrange them into continuous playback. You don't need music. [Create a Mix](https://peakron.net/tutorials/create-your-first-mix).

### What do I need to create a Music Video?

Library videos that have scripts, plus a song or a built-in rhythm. Both options export a video with a matching funscript. [Create a Music Video](https://peakron.net/tutorials/create-your-first-music-video).

## Library

### Where do I organize and edit my media?

Use Library to organize videos and scripts with collections, tags and favorites. Open a script in the editor to adjust its motion and timing. [Manage your Library](https://peakron.net/tutorials/organize-library).

## Devices

### Which devices can I use?

The Handy, Keon, Keon 2, Autoblow Ultra, VacuGlide 2, Lovense, OSR / TCode and OSSM. Other compatible devices can connect through Bluetooth or Buttplug / Intiface. Available axes depend on the device, firmware and connection. [Connect a device](connect-device.md).

### How do I fix a delay between The Handy and the video?

If the entire script is early or late, [calibrate the playback offset](play-video-with-script.md#4-fix-the-sync-offset). If the timing drifts only in one passage, select it in Studio and [shift that passage](https://peakron.net/tutorials/retime-script-actions#shift).

### Can I control my device from the website?

No. Connect your device in the Peakron desktop app.

## Privacy

### Does every feature work offline?

No. Local and Cloud generation both need an internet connection and a valid sign-in. Local keeps the original video on your computer but sends analysis data online. Cloud uploads the video for processing. [Compare Local and Cloud](generate-first-script.md#output-and-processing).

## Account and plans

### What are credits used for?

You use credits to generate scripts with Local or Cloud processing, create a Mix or create a Music Video. Rebuilding an existing Mix or Music Video costs no credits. See [Pricing](https://peakron.net/plans) for current rates.

### Where can I find my credit history?

Open [Account → Credits](https://peakron.net/account/credits). You can filter by date and type, or export a CSV file.

### Why can't I use my email to sign up?

Use a direct email address you can keep accessing. Temporary mailboxes, listed forwarding services and addresses with a `+` tag are blocked. If you already have an account, sign in with the original address.

### How do I subscribe?

Sign in and visit [Pricing](https://peakron.net/plans) for current plans and availability. When an offer is available, purchase it on Patreon and connect it to your Peakron account.

---

Didn't find your answer? [Contact Support](https://peakron.net/support/contact).

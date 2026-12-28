# Connect a device to the Peakron funscript player

Set up The Handy, Keon, Lovense, [OSR2 or SR6 with TCode](#osr2-and-sr6-setup-with-tcode), OSSM or another supported device to follow a funscript in sync with video. Available connections and axes depend on the device and its firmware.

> **Before you start:** have the device's connection key, port or service address ready.

## 1. Add your device

1. In the sidebar, click **Devices**.
2. Click **Add device** and choose your device type.
3. Enter a **Device name** and, if needed, select **Set as default device**.

![Supported device types in Add device](images/device-types.webp)

## 2. Enter the connection details

| Device | What you need |
|---|---|
| The Handy | Connection key |
| Keon / Keon 2 | Wi-Fi and your connection key from FeelConnect |
| Autoblow Ultra / VacuGlide 2 | Device token |
| Lovense | Lovense Remote. Choose Mobile QR or PC Remote. |
| OSR / TCode | For [OSR2 and SR6](#osr2-and-sr6-setup-with-tcode), confirm the controller runs TCode and check which connection it exposes. |
| OSSM | Supported Bluetooth firmware. Prepare the device after connecting. |
| Bluetooth | A Bluetooth adapter and a compatible device |
| Buttplug / Intiface | Intiface Central running, and its local WebSocket address |

> Keep connection keys and device tokens out of screenshots and public posts.

### Example: OSR / TCode

![OSR / TCode connection settings](images/device-connection.webp)

- **USB / Serial:** choose the **Port**, or click **Refresh ports**. Match the **Baud rate** to the firmware.
- **Local network:** choose the connection type and enter the device's address and port.
- **Bluetooth:** select the device and review its outputs.

Change the advanced settings only if the firmware requires it.

### OSR2 and SR6 setup with TCode

In **Devices → Add device**, choose **OSR / TCode** for a TCode-enabled controller. Use the connection configured in its firmware. For USB, match the port and baud rate. For a network connection, match the protocol, address and port. Choose Bluetooth only if the firmware exposes a compatible service.

Before enabling output, compare the tracks in your funscript with the axes configured on your controller.

| Device | What to check in Peakron |
| --- | --- |
| **OSR2** | Start with stroke (L0). Check roll (R1) and pitch (R2) against your build. Leave surge (L1) and sway (L2) off if the controller does not provide them. |
| **SR6** | Check stroke (L0), roll (R1) and pitch (R2). If the firmware is configured for SR6, also check surge (L1) and sway (L2). |
| **Both** | Enable twist (R0) only if the hardware and firmware support it. Leave unsupported outputs disabled. |

Compatibility depends on the controller, firmware and installed hardware. For example, TCodeESP32 registers surge and sway in SR6 mode in its [v0.3](https://github.com/jcfain/TCodeESP32/blob/55922d05541cd31861d3f17b7faa72465018d5fa/ESP32/src/TCode/v0.3/ServoHandler0_3.h#L68-L76) and [v0.4](https://github.com/jcfain/TCodeESP32/blob/55922d05541cd31861d3f17b7faa72465018d5fa/ESP32/src/TCode/v0.4/ServoHandler0_4.h#L68-L82) handlers. Check your own firmware before using the mappings above.

**Only stroke moves?** First [preview the script](play-video-with-script.md#1-open-play-with-script) and check for additional tracks. If it contains only L0, you can [add axes while keeping the original stroke](generate-first-script.md#add-axes-to-an-existing-script). If the tracks are already present, check the output settings below.

## 3. Check the output settings

1. Open the saved device's **Settings** and select the **Output** tab.
2. Check whether each axis is enabled, along with its range and mapping.
3. Save or apply the changes before testing.

An axis listed here doesn't confirm that your hardware supports it. For range, intensity and direction, see [Output range and intensity](https://peakron.net/tutorials/adjust-playback-output).

## 4. Connect and test

1. Click **Connect** and read the status. **Connected** and **Ready to send** describe the current connection.
2. Select a channel and click **Test movement**. Check how the device responds, then click **Stop test**.
3. Return to the player, check the selected device and turn on **Device output**.
4. When you finish, stop output and click **Disconnect**.

With UDP, **Device response not verified** means the app can't confirm that the device received the data.

## Troubleshooting

| Problem | What to do |
|---|---|
| The port or device is missing | Check the connection, system permissions and whether another app is using the device. Then refresh the list. |
| Connected, but testing is unavailable | Check output mappings, unsaved settings and the reason shown in the app. |
| You need to change connection settings | Stop and disconnect the device first. |
| Stop was not confirmed | If the device is still moving, stop it manually. Check the connection before using it again. |
| You no longer use a device | Use **Remove profile**. Your videos and scripts stay in Library. |

---

[View this guide on peakron.net](https://peakron.net/tutorials/connect-device)

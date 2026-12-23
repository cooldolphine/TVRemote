# TV Remote Controller

Turn your **rooted Android phone** into a remote for your Android TV / set-top box (built and tested on a JioSTB). It sends keys over **Wi-Fi (network ADB)** or **Bluetooth (HID)**, so you can pick the lowest-latency option that works for your TV.

> ⚠️ **Requires a rooted Android device.** Root is used to set the phone's Bluetooth device class (`bluetooth.device.class_of_device`) so the STB accepts the phone as a keyboard/remote.

---

## Features

- **Two connection modes:** ADB over Wi-Fi (port 5555) and Bluetooth HID, which can also run together ("Bluetooth + ADB")
- **Full remote keys:** D-pad, OK/Enter, Back, Home, Menu, Esc, Delete, Space, Power
- **Media and volume:** Play/Pause, Rewind, Fast-forward, Volume up/down, Mute
- **Long-press** support for keys
- **Voice commands** (uses the phone's speech recognizer)
- **Home screen widget** and **app shortcuts** for quick actions
- **Notification remote** (runs as a foreground service)
- Cast support (Google Cast)
- Modern Jetpack Compose (Material 3) UI

## Requirements

| Item | Details |
|------|---------|
| Phone | Rooted Android device (tested: Realme GT 2, Android 15) |
| TV / STB | Android TV or STB with debugging enabled (tested: JioSTB JMSB200A, Android 11) |
| Network | Phone and TV on the same Wi-Fi network (for ADB mode) |

## Download

Get the latest APK from the [Releases](../../releases) page and install it on your phone.

## Setup

### ADB over Wi-Fi

1. On the TV, enable **Developer options** and turn on **USB debugging** / network ADB (port 5555).
2. Make sure the phone and TV are on the same Wi-Fi.
3. Open the app, enter the TV's IP address, and tap **Connect**.
4. Accept the **"Allow USB debugging?"** prompt on the TV and tick *Always allow*.

### Bluetooth HID

1. Grant root access to the app when asked.
2. Allow the Bluetooth permissions (Connect, Scan, Advertise).
3. The app sets the Bluetooth device class and registers the phone as an HID device.
4. On the TV, open the accessory pairing screen (on JioSTB: Jio Settings) and pick your phone **from the TV side**.
5. Connect from the app and start using the remote.

The device class change is temporary: rebooting the phone or restarting Bluetooth with the default class (`90,2,12`) restores normal phone behaviour.

## Permissions

| Permission | Why |
|------------|-----|
| Internet / Wi-Fi state | Talk to the TV over ADB |
| Bluetooth (Connect, Scan, Advertise) | Pair and send keys as an HID device |
| Record audio | Voice commands |
| Notifications / Foreground service | Notification remote |
| Root (su) | Change the Bluetooth device class |

## Build from source

1. Clone the repo:
   ```
   git clone https://github.com/Gathin23/TVRemote.git
   ```
2. Open it in Android Studio and let Gradle sync.
3. Build with **Build > Build APK(s)**.

## Troubleshooting

- **ADB won't connect:** check the IP address, that network debugging is on, and that both devices share the same Wi-Fi.
- **Phone not listed in the TV's Bluetooth accessories:** make sure root was granted so the device class is applied, and that the phone is discoverable. Pair from the TV side.
- **Pairing times out:** some STB firmware only accepts keyboard- or gamepad-type devices. Try restarting Bluetooth and pairing again.

## Disclaimer

This app uses root access and ADB. Use it only on devices you own. You are responsible for any changes made to your phone or TV.

## License

MIT, or choose your own license.

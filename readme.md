# BTKey

**BTKey** stands for **Bluetooth Keyboard for Chinese**. It is a companion project that turns your Android phone into a Bluetooth input bridge, so you can simply use the phone's existing keyboard (e.g., Gboard) to type Chinese characters, emojis, or any arbitrary Unicode text and have it sent instantly to a PC (Windows/macOS).

In short: type on your phone with the IME you already use every day → the text shows up on your computer. No special keyboard, no system-IME setup.

## Support / Donations

If BTKey saved you a few minutes of typing every day, consider buying me a coffee ☕ — it keeps the project alive and pays for the test devices.

<a href="https://www.buymeacoffee.com/billy1030" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="32"></a>

Your support goes toward:
- Buying Bluetooth test phones and macOS/Windows hardware for regression testing
- Covering Apple Developer fees for the macOS companion app
- Paying for code-signing certificates so the Windows/macOS builds can be distributed safely

Every contribution, big or small, is appreciated. Thank you! 🙏

### Core Objective & Advantages
Traditional hardware-based remote keyboards (Bluetooth HID profile) only transmit keyboard scan codes, which are limited to standard ASCII keys. They cannot natively transmit complex Unicode payloads such as Chinese Hanzi (`你`, `好`), emojis, or mathematical symbols.

BTKey overcomes this limitation by transmitting text inputs as raw UTF-8 payloads over an active Bluetooth SPP connection. This allows you to:
1.  Reuse your phone's stock keyboard (Gboard, swipe-typing, voice recognition, etc.) as a high-speed input medium — no custom IME required.
2.  Transmit any complex Unicode string instantly, including Chinese, emojis, and mathematical symbols.
3.  Directly paste or input the characters into focused fields on the target device.
4.  Send physical Return/Enter key presses via the dedicated **Return** button to submit forms, send messages, or go to the next line in the active application.
5.  **Remote Send Trigger**: Use global hotkeys on your computer to trigger the phone app's Send operation (Right Shift or Right Command on macOS; Right Shift or Right Control on Windows) for hands-free voice typing flow.
6.  **Auto Reconnect & Watchdog**: Built-in bidirectional `PING`/`PONG` watchdog (10s probe, 25s PC/Mac timeout, 35s Android timeout) automatically detects half-open Bluetooth drops, OS sleep/wake, and Bluetooth toggles, reconnecting automatically with exponential backoff. Also supports optional periodic auto-reconnect by interval (default 0/disabled).

| Project | Transport | Sender (Phone) | Receiver | Target OS |
|---------|-----------|----------------|----------|-----------|
| **BTKey** | Bluetooth Classic (SPP) | `BTKey-Chinese-*.apk` | `BtKeyChinese.exe` / `.app` | Windows 10/11 & macOS |

---

## Screenshots

| Android (Sender) | Windows (Receiver) |
|:---:|:---:|
| <img src="android-v038.png" alt="BTKey Android app v0.38 — type Chinese and send" width="260"> | <img src="pc.png" alt="BTKey Windows settings" width="420"> |
| Type Chinese with Gboard and tap **Send** | Windows tray app settings & connection status |

---

## Quick Start

### Combo A: Windows/macOS + Android Phone (BTKey)

Using Bluetooth Classic SPP (Serial Port Profile). Ideal for desktop/laptop computers.

#### 1. Install the Apps (v0.38)
Download the latest binaries from the [Releases](../../releases) page:
- **Android**: Sideload `BTKey-Chinese-0.38-release.apk` onto your phone. This is a regular app, not a system keyboard.
- **Windows**: Download and run the latest `BtKeyChinese-windows.zip`. The .NET 8 Desktop Runtime is bundled in.
- **macOS**: Download and extract `BtKeyChinese-macOS.zip`, then move `BtKeyChinese.app` to your `/Applications` directory.

#### 2. Pair Your Devices
- **Windows**: Pair your phone in Settings → Bluetooth & devices.
- **macOS**: Pair your phone in System Settings → Bluetooth.
> [!NOTE]
> **Bluetooth Pairing Notes**:
> 1. Clear existing Bluetooth pairing settings on both devices (forget/remove the device on both Android and PC if previously paired).
> 2. Start pairing from the Android device to add the PC, and accept the pairing request on the PC side.

#### 3. Run and Grant Permissions
- **Windows**: Launch the tray app. Setup the auto-start option if prompted.
- **macOS**:
  - Launch `BtKeyChinese.app`.
  - Go to **System Settings → Privacy & Security → Accessibility** and ensure `BTKey` is toggled **ON**.
  > [!IMPORTANT]
  > **macOS Accessibility Permission**:
  > Whenever you rebuild or re-sign `BtKeyChinese.app`, macOS security invalidates the existing permission because the binary hash changed. You must remove `BTKey` from the Accessibility list (using the `-` button) and add it back (or toggle it OFF and ON again) for pasting to work.

#### 4. Type & Send
- On your phone, open the **BTKey** app, tap the text box, type Chinese using Gboard (or any keyboard), and tap **Send**.
- The text is instantly pasted into the focused window/application on your computer.
- Tap the **Return** button on your phone to simulate a physical Enter/Return key press on the target computer (useful for sending messages in chat applications or submitting forms).
- **Remote Send Trigger**: You can trigger the send action from your computer keyboard without touching your phone's screen. Perfect for voice input (keep your hands on the keyboard, speak into your phone, and press the hotkey to commit the text!).
  - **macOS**: Press the **Right Shift** (default) or **Right Command** key (toggled in the status bar menu).
  - **Windows**: Press the **Right Shift** (default) or **Right Control** key (toggled in Settings).

---

---

## Technical Architecture

Both applications share the same network message structure defined in `protocol/PROTOCOL.md`:
`[2-byte Big-Endian Length] + [UTF-8 String Bytes]`

### BTKey (Bluetooth SPP)
```
┌──────────────────────────────┐                  ┌──────────────────────────────┐
│       ANDROID PHONE          │                  │      WINDOWS / macOS         │
│                              │                  │                              │
│  BTKey app                   │                  │  Receiver (Tray / Menu Bar)  │
│  ┌────────────────────────┐  │                  │  ┌────────────────────────┐  │
│  │ EditText + Send button │  │                  │  │ SerialPort / SPP Server│  │
│  │ Recent sends history   │  │                  │  │ Length-prefixed parser │  │
│  └──────────┬─────────────┘  │                  │  │ Paste Engine (Cmd+V /  │  │
│             │ text="你好"    │                  │  │  Unicode injection)    │  │
│             ▼                │                  │  └──────────┬─────────────┘  │
│  BtKeyForegroundService      │   Bluetooth SPP  │             │                │
│  (SPP socket, persistent     │  RFCOMM channel  │             ▼                │
│   notification, survives     │  ------------->  │  ┌────────────────────────┐  │
│   Activity background)       │   UTF-8 bytes    │  │ Focused text editor    │  │
│                              │                  │  │ "你好" appears here    │  │
│                              │                  │  └────────────────────────┘  │
└──────────────────────────────┘                  └──────────────────────────────┘
```
- **Regular App (Android)**: Running BTKey as a regular app rather than a system IME ensures Gboard remains available for typing.
- **Persistent Service**: Android uses a foreground service to maintain the SPP socket connection when the app is minimized.
- **Clipboard Injection & Events**: Windows leverages clipboard paste + Ctrl+V. macOS uses Unicode injection (falling back to AppleScript Cmd+V or CGEvent Cmd+V) to maximize compatibility across applications.

---

## FAQ

**Q: Why doesn't the macOS receiver paste anything?**
A: You likely need to grant Accessibility permissions. Go to **System Settings → Privacy & Security → Accessibility**, remove `BTKey`, and add it again. 

**Q: Why does the macOS app fail to reconnect after a disconnection?**
A: Stale baseband connections, system sleep/wake, or silent RFCOMM drops can interrupt Bluetooth links. v0.38 includes a bidirectional `PING`/`PONG` watchdog (10s probe / 25s timeout), macOS sleep/wake recovery, and exponential backoff reconnection (1s → 15s cap), plus automatic connection to the paired phone on startup.

**Q: Can I filter out other Bluetooth devices from the connecting list on macOS?**
A: Yes, the macOS client automatically filters paired Bluetooth devices by their Class of Device (CoD) major class, showing only phones (Major Class `Phone`) in the menu bar dropdown to avoid clutter from other peripherals.

**Q: Do I need to run setup scripts to install the Windows app?**
A: No. Just download the Windows binary from the [Releases](../../releases) page and double-click to install. It is a self-contained installation.

**Q: Why not use Bluetooth HID keyboard mode?**
A: HID only supports hardware-level keyboard scancodes, which are restricted to standard keyboard characters (~100 ASCII keys). It cannot directly transmit complex Unicode characters like Chinese Hanzi (`你`). SPP handles arbitrary UTF-8 characters natively.

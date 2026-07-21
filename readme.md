# BTKey

Companion project designed to use your Android phone as an input bridge/medium via Bluetooth, allowing you to seamlessly send Chinese characters and arbitrary Unicode characters to a PC (Windows/macOS).

### Core Objective & Advantages
Traditional hardware-based remote keyboards (Bluetooth HID profile) only transmit keyboard scan codes, which are limited to standard ASCII keys. They cannot natively transmit complex Unicode payloads such as Chinese Hanzi (`你`, `好`), emojis, or mathematical symbols. 

BTKey overcomes this limitation by transmitting text inputs as raw UTF-8 payloads over an active Bluetooth SPP connection. This allows you to:
1.  Use your phone's keyboard (e.g., Gboard, swipe-typing, voice recognition) as a high-speed input medium.
2.  Transmit any complex Unicode string instantly.
3.  Directly paste or input the characters into focused fields on the target device.
4.  Send physical Return/Enter key presses via the dedicated **Return** button to submit forms, send messages, or go to the next line in the active application.
5.  **Remote Send Trigger**: Use global hotkeys on your computer to trigger the phone app's Send operation (Right Shift or Right Command on macOS; Right Shift or Right Control on Windows) for hands-free voice typing flow.

| Project | Transport | Sender (Phone) | Receiver | Target OS |
|---------|-----------|----------------|----------|-----------|
| **BTKey** | Bluetooth Classic (SPP) | `BTKey-Chinese-*.apk` | `BtKeyChinese.exe` / `.app` | Windows 10/11 & macOS |

---

## Quick Start

### Combo A: Windows/macOS + Android Phone (BTKey)

Using Bluetooth Classic SPP (Serial Port Profile). Ideal for desktop/laptop computers.

#### 1. Install the Apps
- **Android**: Sideload `release/BTKey-Chinese-0.3.6-debug.apk` onto your phone. This is a regular app, not a system keyboard.
- **Windows**: Download and run `release/BtKeyChinese-0.3-win-x64-setup.exe`. The .NET 8 Desktop Runtime is bundled in.
- **macOS**: Extract `release/BtKeyChinese-macOS.zip` and move `BtKeyChinese.app` to your `/Applications` directory.

#### 2. Pair Your Devices
- **Windows**: Pair your phone in Settings → Bluetooth & devices.
- **macOS**: Pair your phone in System Settings → Bluetooth.

#### 3. Run and Grant Permissions
- **Windows**: Launch the tray app. Setup the auto-start option if prompted.
- **macOS**:
  - Launch `BtKeyChinese.app`.
  - Go to **System Settings → Privacy & Security → Accessibility** and ensure `BTKey Chinese` is toggled **ON**.
  > [!IMPORTANT]
  > **macOS Accessibility Permission**:
  > Whenever you rebuild or re-sign `BtKeyChinese.app`, macOS security invalidates the existing permission because the binary hash changed. You must remove `BTKey Chinese` from the Accessibility list (using the `-` button) and add it back (or toggle it OFF and ON again) for pasting to work.

#### 4. Type & Send
- On your phone, open the **BTKey** app, tap the text box, type Chinese using Gboard (or any keyboard), and tap **Send**.
- The text is instantly pasted into the focused window/application on your computer.
- Tap the **Return** button on your phone to simulate a physical Enter/Return key press on the target computer (useful for sending messages in chat applications or submitting forms).
- **Remote Send Trigger**: You can trigger the send action from your computer keyboard without touching your phone's screen. Perfect for voice input (keep your hands on the keyboard, speak into your phone, and press the hotkey to commit the text!).
  - **macOS**: Press the **Right Shift** (default) or **Right Command** key (toggled in the status bar menu).
  - **Windows**: Press the **Right Shift** (default) or **Right Control** key (toggled in Settings).

---

---

## Repository Structure

```
├── android/            # BTKey Android App (Kotlin)
├── windows/            # BTKey Windows .NET 8 WPF Tray App
├── macos/              # BTKey macOS companion Swift app
│   ├── Sources/        # Swift Source code (BtKeyMac / BtKeyCore)
│   └── Package.swift   # Swift Package description
├── protocol/           # Wire protocol specs (shared)
├── release/            # Pre-compiled APKs, EXEs, and ZIPs
└── scripts/            # Build and environment setup shell/batch scripts
```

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

## Development & Build Guide

### Setup Toolchain
On macOS, you can set up all dependencies (JDK, .NET, Android SDK tools) using:
```bash
./scripts/setup-dev-env.sh
```

### Build Targets

#### Android App (BTKey)
```bash
cd android && ./gradlew :app:assembleDebug
```

#### Windows Tray App
Building the app from source requires the **.NET 8 SDK** to be installed on your development machine.

* **Development Build**:
  ```bash
  # Local debug build (cross-platform targeted)
  cd windows && dotnet build BtKeyChinese.sln -c Debug -p:EnableWindowsTargeting=true
  ```

* **Production Publishing Options**:
  * **Self-Contained (Recommended for distribution)**: Packages the entire .NET runtime inside a single `.exe` file. The target PC does not need any .NET version pre-installed.
    ```bash
    dotnet publish BtKeyChinese.TrayApp -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o publish/
    ```
  * **Framework-Dependent**: Generates a very small binary, but the target Windows machine must have the .NET 8 Desktop Runtime installed.
    ```bash
    dotnet publish BtKeyChinese.TrayApp -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o publish/
    ```

#### macOS Companion App
```bash
./scripts/build-macos-app.sh
```
This script compiles the Swift application, structures it into `macos/BtKeyChinese.app`, and applies ad-hoc codesigning.

---

## FAQ

**Q: Why doesn't the macOS receiver paste anything?**
A: You likely need to grant Accessibility permissions. Go to **System Settings → Privacy & Security → Accessibility**, remove `BTKey Chinese`, and add it again. 

**Q: Why does the macOS app fail to reconnect after a disconnection?**
A: Stale baseband connections or cold starts could cause connection failures. The current version resolves this by automatically scheduling a background retry loop every 2 seconds on connection failure, disconnect, or timeout (connection attempts are aborted and retried after a 10-second timeout). Additionally, the app automatically connects to the paired phone on startup (or the last-connected phone if multiple are paired).

**Q: Can I filter out other Bluetooth devices from the connecting list on macOS?**
A: Yes, the macOS client automatically filters paired Bluetooth devices by their Class of Device (CoD) major class, showing only phones (Major Class `Phone`) in the menu bar dropdown to avoid clutter from other peripherals.

**Q: Do I need to run setup scripts to install the Windows app?**
A: No. Just download `BtKeyChinese-0.3-win-x64-setup.exe` and double-click to install. It is a self-contained installation.

**Q: Why not use Bluetooth HID keyboard mode?**
A: HID only supports hardware-level keyboard scancodes, which are restricted to standard keyboard characters (~100 ASCII keys). It cannot directly transmit complex Unicode characters like Chinese Hanzi (`你`). SPP handles arbitrary UTF-8 characters natively.

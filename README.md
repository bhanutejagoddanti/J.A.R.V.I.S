<p align="center"><img src="jarvis-hud.svg" alt="J.A.R.V.I.S." width="100%"></p>

# J.A.R.V.I.S. — the apps

Ready-to-run programs only. One AI brain (the **server**) on your computer, and the apps that talk to it: the **laptop app** for
Mac and Windows and the **phone app** for Android.

| | Mac | Windows | Android |
|---|---|---|---|
| **Server** (start it first) | [mac/JARVIS-Server-macOS.zip](mac/JARVIS-Server-macOS.zip) | [windows/JARVIS-Server.exe](windows/JARVIS-Server.exe) | — |
| **Laptop app** | [mac/JARVIS-Laptop-macOS.dmg](mac/JARVIS-Laptop-macOS.dmg) | [windows/JARVIS-Laptop-Setup.exe](windows/JARVIS-Laptop-Setup.exe) | — |
| **Phone app** | — | — | [android/JARVIS-Phone.apk](android/JARVIS-Phone.apk) |

**Step by step, with how to stop each program:** [Mac](mac/README.md) · [Windows](windows/README.md).

To download a file: open it here, then **Download raw file** (↓).
The Mac programs are for Macs with Apple silicon (M1 or newer). The Windows programs are for 64-bit Windows 10 or 11. The phone app needs Android 8 or newer on a 64-bit phone.

## 1. Start the server

You need a Gemini API key, free from [aistudio.google.com](https://aistudio.google.com/apikey).

- **Mac:** unzip `JARVIS-Server-macOS.zip` and double-click **JARVIS Server**. The first time, macOS blocks it: see
  [Opening on a Mac](#opening-on-a-mac). **Windows:** double-click `JARVIS-Server.exe`; if SmartScreen warns, **More info → Run anyway**.
- The first start asks for your Gemini key. It is kept on your computer only, readable by you alone, with JARVIS's memory
  (Mac `~/Library/Application Support/JARVIS Server`, Windows `%APPDATA%\JARVIS Server`).
- The window shows the **server address** and a **pairing code**. Press **Enter** for another code; each code works once, for 5 minutes.
  Keep the window open: closing it stops the server.
- Anyone on the same Wi-Fi can reach the server (a device still needs a pairing code). Use it only in a home network you trust.

## Opening on a Mac

The Mac programs are not signed by Apple (that needs a paid Apple Developer account), so the first time macOS says it
**cannot open** them or **cannot check them for malicious software**. Once per program:

1. Open the program and click **Done** (or **OK**) in the warning.
2. Open **System Settings → Privacy & Security** and scroll down to **Security**.
3. Next to *"JARVIS Laptop" was blocked…* (or *JARVIS Server*), click **Open Anyway**, enter your Mac password, then **Open Anyway** again.

From then on it opens normally. (On macOS 14 and older, right-click the program → **Open** → **Open** also works.)

If macOS says the program **is damaged**, the download was marked as unsafe. In Terminal, run for the app:

```
xattr -dr com.apple.quarantine "/Applications/JARVIS Laptop.app"
```

or for the server, in the folder where you unzipped it: `xattr -d com.apple.quarantine "JARVIS Server"`.

## 2. The laptop app

- **Mac:** open the `.dmg` and drag **JARVIS Laptop** onto **Applications**, then open it from Applications. The first time, macOS
  blocks it: see [Opening on a Mac](#opening-on-a-mac). Then allow Screen Recording, Accessibility and Microphone for **JARVIS Laptop** when macOS asks.
- **Windows:** run `JARVIS-Laptop-Setup.exe` (no administrator needed; remove it in Settings → Apps).
- Click the orb → **⛶** → under **Server** check the address (on the server's computer `ws://127.0.0.1:8000`) → paste the pairing
  code → **Pair**.

## 3. The phone app

- Open `JARVIS-Phone.apk` on the phone and allow installing from this source. If **Play Protect** warns: **More details → Install anyway**.
- In the app, type the server address the server window shows for Wi-Fi (for example `ws://192.168.0.5:8000`), then a pairing code.
- The phone and the server's computer must be on the same Wi-Fi.
- **To close it, swipe JARVIS away in the recent apps.** The conversation, the orb, the notification and the microphone all end.
  Back and Home only leave the window; JARVIS goes on.

## Safety

JARVIS asks before paying, sending messages, deleting, entering passwords or changing security settings, and you can stop it at any
time. Pictures of your screen stay in memory unless you choose to keep them. None of the programs is signed by Apple, Microsoft or
Google, so each system warns once.

## Licence

Free for personal, non-commercial use. No selling, re-uploading or modifying, and no warranty: see [LICENSE](LICENSE).
The apps contain open-source parts with their own licences, listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). The "Hey Jarvis"
wake word models ([openWakeWord](https://github.com/dscripka/openWakeWord), CC BY-NC-SA 4.0) are for non-commercial use only.

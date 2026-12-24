# J.A.R.V.I.S. on a Mac

For Macs with Apple silicon (M1 or newer). Start the **server** first, then the **laptop app**.

| File | What it is |
|---|---|
| [JARVIS-Server-macOS.zip](JARVIS-Server-macOS.zip) | the server: JARVIS's brain |
| [JARVIS-Laptop-macOS.dmg](JARVIS-Laptop-macOS.dmg) | the laptop app: the orb that sees, listens and works on your Mac |

To download: click the file, then **Download raw file** (↓).

---

## The server

### Run

1. Unzip `JARVIS-Server-macOS.zip` and move **JARVIS Server** wherever you like (for example into Applications).
2. Double-click **JARVIS Server**. A Terminal window opens.
3. **First time only:** macOS blocks it (see [Allowing the apps](#allowing-the-apps)). Then the window asks for your Gemini API key,
   free from [aistudio.google.com](https://aistudio.google.com/apikey). It is kept on this Mac only, readable by you alone.
4. After about 10 seconds the window shows the **server address** and a **pairing code**:
   ```
   Server address for the apps:
     ws://127.0.0.1:8000  (this computer)
     ws://192.168.0.5:8000  (phones and laptops on the same Wi-Fi)

   Pairing code: …   (once, for 5 minutes)
   ```
   Press **Enter** in the window for a new code. Keep the window open while you use JARVIS.

### Stop

- Close the server's Terminal window, or click in it and press **Ctrl+C**.

Your key, devices and memory stay in `~/Library/Application Support/JARVIS Server` for the next start.

---

## The laptop app

### Install and run

1. Open `JARVIS-Laptop-macOS.dmg` and drag **JARVIS Laptop** onto **Applications**.
2. Open **JARVIS Laptop** from Applications (or Launchpad, or Spotlight: Cmd+Space, "JARVIS").
3. **First time only:** macOS blocks it (see [Allowing the apps](#allowing-the-apps)), then asks for Screen Recording, Accessibility and
   Microphone. Allow them for **JARVIS Laptop**. Some of them need the app to be opened again.
4. The **orb** appears on your screen. JARVIS has no Dock icon and is not in Cmd+Tab: the orb is the app.
5. Click the orb → **⛶** → under **Server**, check the address (`ws://127.0.0.1:8000` when the server is on this Mac) → **Connect**.
   Paste the server's pairing code → **Pair**. This is needed only once.

Talk to it by clicking the orb, or say **"Hey Jarvis"** if you turned that on in the panel.

### Quick commands

With **Allow control** on (⛶ panel), type these in the bar. They run at once, without AI: `open Notes`, `new tab`, `copy`,
`scroll down`, `keep scrolling`, `search YouTube for jazz`, `google weather`, `type hello`, `click Save`. Everything else goes to JARVIS's AI.

JARVIS stops a step when you say "stop", click, press a key or lock the screen (⛶ → **Stop when I click or type**).

### Stop

Click the orb → **⛶** → **⏻ Quit JARVIS** (at the top). It stops what it is doing, turns off the microphone and closes.

If the app does not react:

- **Activity Monitor:** open it (Cmd+Space, "Activity Monitor"), type **JARVIS** in the search field, select **JARVIS Laptop**,
  click **✕** at the top, then **Quit**.
- **Or Terminal:**
  ```
  pkill -f "JARVIS Laptop.app"
  ```

To stop only what JARVIS is doing right now, without quitting the app, press the emergency stop **Ctrl+Option+J** (⌃⌥J) (the panel shows it under
**Emergency stop**). It works in every app.

### Uninstall

Quit it, drag **JARVIS Laptop** from Applications to the Bin, and remove it in **System Settings → Privacy & Security** under Screen
Recording, Accessibility and Microphone. Its settings are in `~/Library/Application Support/JARVIS Laptop`.

---

## Allowing the apps

The apps are not signed by Apple, so the first time macOS says *"Apple could not verify … is free of malware"*. Once per app:

1. Click **Done** (not "Move to Bin").
2. Open **System Settings → Privacy & Security** and scroll down to **Security**.
3. Next to *"JARVIS Laptop" was blocked…* (or *JARVIS Server*), click **Open Anyway**, enter your Mac password, and **Open Anyway** again.

The button shows for about an hour after the blocked attempt. On macOS 14 and older, right-click the app → **Open** → **Open** also works.

If macOS says the app **is damaged**, run in Terminal, then open it again:

```
xattr -dr com.apple.quarantine "/Applications/JARVIS Laptop.app"
```

For the server, in the folder where it is: `xattr -d com.apple.quarantine "JARVIS Server"`.

## If something does not work

| Problem | What to do |
|---|---|
| The laptop app does not connect | Is the server's window open? Is the address under **Server** the one the server shows? |
| "Is another JARVIS server already running on port 8000?" | A server is already running: close the other window first. |
| The pairing code is refused | Codes work once, for 5 minutes. Press **Enter** in the server window for a new one. |
| JARVIS cannot see or click | Check Screen Recording and Accessibility for **JARVIS Laptop** in Privacy & Security, then reopen the app. |

# J.A.R.V.I.S. on Windows

For 64-bit Windows 10 or 11. Start the **server** first, then the **laptop app**.

| File | What it is |
|---|---|
| [JARVIS-Server.exe](JARVIS-Server.exe) | the server: JARVIS's brain |
| [JARVIS-Laptop-Setup.exe](JARVIS-Laptop-Setup.exe) | the installer of the laptop app: the orb that sees, listens and works on your PC |

To download: click the file, then **Download raw file** (↓). If the browser warns about the download, choose **Keep**.

---

## The server

### Run

1. Put **JARVIS-Server.exe** wherever you like (for example in Documents) and double-click it.
2. **First time only:** if **Windows protected your PC** appears, click **More info → Run anyway**. If the Windows firewall asks,
   allow **Private networks** only, so your phone can reach it over your home Wi-Fi.
3. A black window opens and asks for your Gemini API key, free from [aistudio.google.com](https://aistudio.google.com/apikey).
   It is kept on this PC only, in your own user folder.
4. After about 10 seconds the window shows the **server address** and a **pairing code**:
   ```
   Server address for the apps:
     ws://127.0.0.1:8000  (this computer)
     ws://192.168.0.5:8000  (phones and laptops on the same Wi-Fi)

   Pairing code: …   (once, for 5 minutes)
   ```
   Press **Enter** in the window for a new code. Keep the window open while you use JARVIS.

### Stop

- Close the server's black window (✕), or click in it and press **Ctrl+C**.

Your key, devices and memory stay in `%APPDATA%\JARVIS Server` for the next start.

---

## The laptop app

### Install and run

1. Run **JARVIS-Laptop-Setup.exe**. If **Windows protected your PC** appears, click **More info → Run anyway**.
   It installs for you only and needs no administrator. You can choose a desktop shortcut and starting JARVIS when you sign in.
2. Start **JARVIS Laptop** from the Start menu (or the desktop shortcut). The installer can also start it at the end.
3. The **orb** appears on your screen. It is the app: JARVIS has no taskbar button.
4. Click the orb → **⛶** → under **Server**, check the address (`ws://127.0.0.1:8000` when the server is on this PC) → **Connect**.
   Paste the server's pairing code → **Pair**. This is needed only once.
5. If Windows asks for the microphone, allow it (Settings → Privacy & security → Microphone → let desktop apps use it).

Talk to it by clicking the orb, or say **"Hey Jarvis"** if you turned that on in the panel.

### Quick commands

With **Allow control** on (⛶ panel), type these in the bar. They run at once, without AI: `open Notes`, `new tab`, `copy`,
`scroll down`, `keep scrolling`, `search YouTube for jazz`, `google weather`, `type hello`. Everything else goes to JARVIS's AI.

JARVIS stops a step when you say "stop" or lock the screen.

### Stop

Click the orb → **⛶** → **⏻ Quit JARVIS** (at the top). It stops what it is doing, turns off the microphone and closes.

If the app does not react:

- **Task Manager:** press **Ctrl+Shift+Esc**, find **JARVIS Laptop** under Processes (type JARVIS in the search box at the top),
  select it and click **End task**.
- **Or Command Prompt / PowerShell:**
  ```
  taskkill /F /IM "JARVIS Laptop.exe"
  ```

To stop only what JARVIS is doing right now, without quitting the app, press the emergency stop **Ctrl+Alt+J** (the panel shows it under
**Emergency stop**). It works in every app.

If you chose **Start JARVIS when I sign in**, it starts again at your next sign-in. To turn that off: Task Manager → **Startup apps**
→ **JARVIS Laptop** → **Disable**.

### Uninstall

**Settings → Apps → Installed apps → JARVIS Laptop → Uninstall.** Its settings are in `%APPDATA%\JARVIS Laptop`.

---

## If something does not work

| Problem | What to do |
|---|---|
| The laptop app does not connect | Is the server's window open? Is the address under **Server** the one the server shows? |
| The phone cannot reach the server | Allow **JARVIS-Server** for Private networks: Windows Security → Firewall & network protection → Allow an app through firewall. |
| "Is another JARVIS server already running on port 8000?" | A server is already running: close the other window first. |
| The pairing code is refused | Codes work once, for 5 minutes. Press **Enter** in the server window for a new one. |

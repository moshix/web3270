# web3270 — 3270 Terminal Emulator in Your Browser

A full-featured TN3270 terminal emulator. Each program is a single file:
no Java, no browser plugins, nothing else to install.

![Screenshot](web3270.png)

---

## Which one do I need?

There are three ways to use it. All three show the same terminal.

| | **web3270** | **appweb3270** | **3270 Terminal.app** |
|---|---|---|---|
| What it is | A server | A program for your own computer | A Mac application |
| The terminal shows in | Each user's browser | Your default browser | Its own window |
| Runs on | Linux, macOS, Windows | Linux, macOS, Windows | macOS 13 or newer |
| Users | Many at once | You | You |
| Host | Chosen by the user, or locked | Chosen by you | Chosen by you |
| Good for | Shared or public access, labs, kiosks | Your own workstation | Your own Mac, from the Dock |

- **web3270** runs on a server. People open a web page and get a terminal.
  They install nothing.
- **appweb3270** runs on your own computer. Start it and the terminal
  opens in your browser. It serves only your computer and quits by itself
  shortly after you close the tab.
- **3270 Terminal.app** is appweb3270 as a real Mac application: its own
  window, Dock icon and menus. No browser needed.

---

## Download

All files are on the GitHub release page. `x.x.x.x` is the version.

| You want | File |
|---|---|
| web3270 server | `web3270-x.x.x.x-<os>-<arch>` |
| appweb3270 | `appweb3270-x.x.x.x-<os>-<arch>` |
| Mac application | `3270Terminal-x.x.x.x-macos-app.tar.gz` |

`<os>-<arch>` is one of `linux-amd64`, `linux-arm64`, `darwin-amd64`
(Intel Mac), `darwin-arm64` (Apple silicon Mac) or `windows-amd64.exe`.
appweb3270 also comes as `darwin-universal` (both kinds of Mac).

---

## Quick start

### web3270 (server)

```bash
./web3270 -listen :8080 -host mainframe.example.com -port 3270
```

Then open `http://<your-server>:8080/web3270` in a browser.

### appweb3270 (your computer, in the browser)

```bash
chmod +x appweb3270
./appweb3270
```

The terminal opens in your browser. Type the host and port, pick a model
and codepage, and press Connect.

- **Windows:** double-click the `.exe`. A console window shows the address
  and any errors; closing it quits the program.
- **macOS:** a downloaded file is blocked by Gatekeeper the first time.
  Run once: `xattr -d com.apple.quarantine appweb3270-x.x.x.x-darwin-arm64`.
  On a Mac, appweb3270 opens its own window like the Mac application;
  add `-browser` to use the browser instead.

### 3270 Terminal.app (Mac)

1. Unpack the download (double-click the `.tar.gz`).
2. Drag **3270 Terminal.app** to Applications.
3. The first time, macOS blocks it because it does not come from the App
   Store. Either open **System Settings > Privacy & Security** and click
   **Open Anyway**, or run once in Terminal:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/3270 Terminal.app"
   ```

4. Start it from Applications, Launchpad, Spotlight or the Dock.

What is different from the browser:

- **Links** on the 3270 screen open in your normal web browser.
- **File Transfer** asks where to save a download, with the usual Mac
  save dialog; uploads use the usual open dialog.
- **Copy and paste** with Cmd-C and Cmd-V. **Cmd-W** closes the window
  and quits; so does **Cmd-Q**.
- Function keys and Ctrl keys go to the terminal, as in the browser.
- Window size and position are remembered. So are your settings and
  connection history (kept apart from your browser's).

---

## Connecting

| Field | What to enter | Default |
|---|---|---|
| **Host** | Name or IP address of the TN3270 server | from `-host` |
| **Port** | TN3270 port | from `-port` |
| **LU** | TN3270E LU name, only if your host needs one | empty |
| **Model** | Screen size, see below | Model 4 |
| **Codepage** | EBCDIC codepage | CP 1047 |

The Host field remembers your last 10 connections (with their model,
codepage and theme) and offers them as you type.

### Terminal models

| Model | Size | Notes |
|---|---|---|
| 2 | 24 × 80 | Standard 3270 |
| 3 | 32 × 80 | More rows |
| 4 | 43 × 80 | Large screen (default) |
| 5 | 27 × 132 | Wide |
| Custom | up to 90 × 250 | Any size in between |

### Codepages

CP 1047 (default), CP 037 (US), CP 500 (International), CP 273 (German),
CP 275 (Brazil), CP 277 (Danish), CP 278 (Swedish), CP 280 (Italian),
CP 284 (Spanish), CP 285 (UK), CP 297 (French), CP 310 (APL/Graphics)
and Bracket.

---

## Using the terminal

### Keys

| Key | 3270 function |
|---|---|
| `Enter` | Enter |
| `Escape` | Clear |
| `F1`–`F12` | PF1–PF12 |
| `Shift+F1`–`F12` | PF13–PF24 |
| `Ctrl+1` / `Ctrl+2` / `Ctrl+3` | PA1 / PA2 / PA3 |
| Right `Alt` (Mac) | Enter |
| Right `Cmd` (Mac) | PA1 |
| `Tab` / `Shift+Tab` | Next / previous input field |
| Arrow keys | Move the cursor |

Every key can be changed: open **Settings** (the gear), click a function,
press the new key. **Reset Defaults** brings back the table above.
**Show AID keys** shows buttons for the 3270 keys on screen, handy on a
tablet or phone.

### Copy and paste

Select text with the mouse and press `Ctrl+C` (`Cmd+C` on a Mac). `Ctrl+V`
(`Cmd+V`) pastes into the input fields.

### Links

Web addresses (http and https) on the 3270 screen are underlined. Click
one and it opens in a new browser tab (in the Mac application: in your
web browser).

### Bigger or smaller text

Use the **−** and **+** buttons in the status bar at the bottom. They
step through the font sizes 10 to 24 px; the terminal grows and shrinks
with the text. The same setting is under **Settings > Size**.

### Status bar

```
Connected  Row: 21  Col: 36  OVR  Connected to host (Model 3) 1 min   − +  web3270 v4.x.x.x  ⓘ
```

| Part | Meaning |
|---|---|
| Connected / Disconnected | Connection state |
| Row / Col | Cursor position |
| OVR / INS | Overwrite or insert mode |
| Message | Connection info, transfer progress, errors |
| − + | Text smaller / bigger |
| Version | web3270 version |
| ⓘ | Copyright and information |

---

## Settings

Open **Settings** with the gear. Everything is saved in the browser (or
the Mac application) and is back the next time.

- **Color theme:** 3279 (authentic IBM colours, default), Chalk,
  Earthsong, FunForrest, Kolorit, Ubuntu, Green Screen. Switches at once.
- **Font:** IBM Plex Mono (default), Courier New, Consolas, Liberation
  Mono, Fira Code, Source Code Pro, JetBrains Mono, System Mono, or any
  font installed on your computer.
- **Size:** 10 to 24 px (also the − + buttons).
- **Keyboard map:** see Keys above.
- **Auto-reconnect:** after a dropped connection, try again after 1 s,
  2 s, 4 s ... up to every 30 s.

---

## File Transfer (IND$FILE)

Send files to the host and receive files from it. Click **File Transfer**
in the top bar.

**Receive (host to your computer)**

1. Choose **Receive**.
2. Enter the host dataset or file name.
3. Choose **ASCII** (text, converted) or **Binary** (unchanged).
4. Click **Transfer**. The file is saved like any download.

**Send (your computer to the host)**

1. Choose **Send** and pick the file.
2. Choose the host type: **TSO**, **VM/CMS** or **CICS**.
3. Set the options you need:
   - TSO: record format (F, V, U), LRECL, BLKSIZE, space (tracks,
     cylinders, avblock), append.
   - VM/CMS: record format (F, V), LRECL.
4. Click **Transfer**.

Both DFT (most hosts) and CUT (older hosts) are supported. The DFT buffer
size can be set from 256 to 32,768 bytes (default 4,096): larger is
faster on a good line, smaller is safer on a poor one.

---

## web3270 server options

```
web3270 [-listen :port] [-host hostname] [-port tn3270port] [-model 3279-N]
        [-lu NAME] [-lock] [-tls-cert file -tls-key file]
```

| Option | Meaning | Default |
|---|---|---|
| `-listen` | Address and port to serve on | `:8080` |
| `-host` | Host shown in the connect box | `localhost` |
| `-port` | Port shown in the connect box | `3270` |
| `-model` | `3279-2`, `3279-3`, `3279-4` or `3279-5` | `3279-4` |
| `-lu` | TN3270E LU name | none |
| `-lock` | Users cannot change host and port | off |
| `-tls-cert`, `-tls-key` | Serve HTTPS with this certificate | off |
| `-trusted-proxies` | Reverse proxies whose client address may be trusted | none |
| `-nop-seconds` | Send a keepalive to the host every N seconds | off |

### Examples

```bash
# A local MVS system
./web3270 -listen :8080 -host localhost -port 3270

# HTTPS, host locked (kiosk)
./web3270 -listen :443 -host mvs.example.com -port 2300 -lock \
          -tls-cert cert.pem -tls-key key.pem

# Smaller screen
./web3270 -listen :9090 -host zos.internal -port 3270 -model 3279-2
```

### Kiosk mode (`-lock`)

With `-lock` the Host and Port fields cannot be changed and the terminal
connects as soon as the page opens. Use it for shared terminals, labs or
public access to one system.

**Without `-lock`, anyone who can reach the server can use it to connect
to any host and port.** Lock it, or keep it on a private network.

### Links to a host

A bookmark can fill in the connect box:

```
http://your-server:8080/web3270?host=mvs.example.com&port=3270&model=4&codepage=1047
```

### Built-in limits

- At most 5 sessions per IP address and 50 in total.
- WebSocket messages up to 2 MB.
- Same-origin check on the WebSocket.

---

## appweb3270 options

```
appweb3270 [-host H] [-port P] [-model 3279-N] [-lu NAME] [-browser]
           [-no-browser] [-idle-exit 30s] [-listen 127.0.0.1:PORT]
```

| Option | Meaning |
|---|---|
| `-host`, `-port` | Fill in the connect box |
| `-model 3279-N` | Preselect model 2, 3, 4 or 5 |
| `-lu NAME` | Fill in the TN3270E LU name |
| `-browser` | Mac: use the browser instead of its own window |
| `-no-browser` | Open nothing, just print the address to open |
| `-idle-exit 30s` | Quit this long after the last browser tab closes (0 = never) |
| `-listen` | Another port on 127.0.0.1 (default 32700) |
| `-version` | Print the version |

appweb3270 only accepts connections from your own computer, and only from
the browser tab it opened itself (the address carries a one-time secret).

Keep the port fixed: your connection history is stored per address. If
port 32700 is busy (for example a second copy is running) a random port
is used and the history is empty for that run.

On a remote Linux box without a desktop, forward the port and open the
printed address on your own computer:

```bash
ssh -L 32700:127.0.0.1:32700 user@remote-box
./appweb3270 -no-browser
```

---

## Requirements

- A current web browser (web3270, appweb3270), or macOS 13 or newer
  (3270 Terminal.app).
- A network path to a TN3270 host.

---

## License

web3270, appweb3270 and 3270 Terminal.app are copyright 2027 by moshix.
All rights reserved.

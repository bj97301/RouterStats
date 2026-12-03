# RouterStats

Your ASUS router's CPU, memory, internet, ping and connected devices in the macOS menu bar, styled after iStat Menus.

The menu bar shows a CPU history graph and a RAM pie. Click it for the full panel; hover a section to see its history.

<p>
  <img src="docs/panel.png" width="290" alt="RouterStats panel">
  <img src="docs/flyout-ping.png" width="391" alt="Ping history flyout">
</p>

## What it shows

| Section | Details |
|---|---|
| **CPU** | Overall usage, router temperature, history graph |
| **Cores** | Usage ring for each core |
| **Memory** | Used / total RAM |
| **Internet** | Connected or offline, public IP, live download and upload speed |
| **Ping** | Ping, ping deviation (jitter) and packet loss, measured from your Mac |
| **Devices** | Count per band; hover for every device with its band, IP and signal strength |
| **Ports** | Link speed of each Ethernet port |
| **Uptime / Firmware** | Router uptime, firmware version, update notice |

Hovering CPU, Cores, Memory, Internet, Ping or Devices opens a side panel with up to a year of history (10 minutes to 1 year). Pick the time range in its top-right corner, and hover the graph to see the time and values.

The menu bar icon turns red if the router stops answering or the internet goes down. Right-click it for **Open Network Map**, **Settings…** and **Quit**.

## Requirements

- An ASUS router with the standard ASUS web interface (ROG, ZenWiFi, RT-series and so on, including Asuswrt-Merlin)
- macOS 13 or later
- Xcode Command Line Tools for building (`xcode-select --install`)

## Install

```sh
git clone https://github.com/bj97301/RouterStats.git
cd RouterStats
./install.sh
```

This builds the app, installs it to `~/Applications/RouterStats.app` and sets it to start at login.

On first launch a setup window asks for:

<img src="docs/setup.png" width="440" alt="Setup window">

- **Router address**: filled in with your Mac's default gateway. Use `https://192.168.1.1:8443` style if your router only allows HTTPS.
- **Username and password**: the ones you use for the router's web page.
- **Ping target**: the host to ping, `8.8.8.8` by default.

RouterStats tests the login before saving anything. The password is stored in your macOS Keychain, readable only by this Mac. The address, username and ping target are kept in the app's preferences. To change them later, right-click the menu bar icon and choose **Settings…**.

### Scripted setup

You can configure it without the window, with the password on standard input:

```sh
~/Applications/RouterStats.app/Contents/MacOS/RouterStats --configure 192.168.1.1 admin 8.8.8.8 < password.txt
```

## Uninstall

```sh
./uninstall.sh          # remove the app and login item
./uninstall.sh --all    # also delete settings, history and the saved password
```

## How it works

RouterStats uses the router's own web API, the same `login.cgi` and `appGet.cgi` endpoints the ASUS app uses. It signs in once, keeps the session token and asks for stats every 2 seconds. The device list, port speeds and firmware are refreshed every 30 seconds. Nothing is sent anywhere except your router.

Ping runs from your Mac (`/sbin/ping`), so it doesn't add load to the router. Ping deviation is the change from one ping to the next, the same way the ASUS Game Dashboard calculates it.

History is kept for a year in `~/Library/Application Support/RouterStats/history.json`: full 2-second detail for the last 24 hours, one averaged point per minute for the last week, then one per 30 minutes (about 2.5 MB for a full year). To spare your SSD, the file is rewritten only every 15 minutes, and also when RouterStats quits, the Mac sleeps or shuts down, or launchd stops it.

The format is unchanged. It's one JSON object of parallel arrays, all the same length and oldest first:
`t` (Unix seconds), `cpu` (%), `mem` (% used), `down`/`up` (bytes/s), `temp` (°C), `ping`/`dev` (ms), `devices` (count), `cores` (array of per-core % arrays), and `compacted` (the number of leading points that are averages). `-1` means no reading. Tools that read it should open it read-only and expect data up to 15 minutes old. For near-live values, read `latest.json` in the same folder instead. It holds the newest reading as one flat object with the same keys and units (`cores` is a flat array), about 300 bytes, rewritten atomically every 15 seconds:
`{"cores":[3,5,2,4],"cpu":3.5,"dev":1.2,"devices":42,"down":51234,"mem":38.1,"ping":12.4,"t":1796342400.1,"temp":61,"up":8123}`

It also carries the rest of the panel, refreshed every 2 s in the app (devices, ports and firmware every 30 s):

| Key | Type | Meaning |
|---|---|---|
| `memUsedMB`, `memTotalMB` | number | router RAM in MB |
| `connected` | bool | router reports its internet link up |
| `publicIp` | string or null | WAN address |
| `pingTarget` | string | host pinged from the Mac |
| `loss` | number | ping loss %, 0–100 |
| `devicesByBand` | object | `{"2.4": n, "5": n, "6": n, "wired": n}` |
| `deviceList` | array | `[{"name", "band", "ip", "rssi"}]`, sorted by name, at most 150. `band` uses the keys above; `rssi` is dBm or null |
| `ports` | array | `[{"name": "WAN", "speed": "10G"}]`, `speed` is `–` (en dash) when unplugged |
| `uptime` | number | router uptime in seconds |
| `firmware` | string | e.g. `3.0.0.6.102_37000` |
| `firmwareUpdate` | bool | the router says an update is available | It only covers the time your Mac was awake with RouterStats running.

## Troubleshooting

**The icon doesn't appear in the menu bar**
- Menu bar managers like Bartender or Ice hide new items by default. Set RouterStats to always show.
- Check **System Settings → Menu Bar → Allow in the Menu Bar** and make sure RouterStats is on.
- If macOS asks again for Keychain access after every reinstall, install with a real signing certificate: `SIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)" ./install.sh`, then choose Always Allow once.
- If you started the app from a terminal or another app, macOS may file its menu bar item under that app instead. Start it with `./install.sh` (it runs through launchd) or log out and back in.

**"The router rejected that username or password"**: check you can sign in to the router's web page with the same login. After several failed attempts ASUS routers block logins for a few minutes.

**macOS asks to allow Keychain access after rebuilding**: the app is signed locally, so a rebuilt copy counts as a new app. Choose **Always Allow**.

## License

MIT

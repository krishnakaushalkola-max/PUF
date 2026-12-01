# SRAM-PUF device authentication over HTTPS

An ESP32 proves its identity to a cloud server using a key that is **never stored on the chip**. The key is rebuilt at every
power-up from the chip's own SRAM start-up pattern (a PUF, a physically unclonable function) and used to answer a
one-time challenge. This project contains the complete demo: firmware for two ESP32 boards, a Flask cloud server and three web pages.

## How it works

1. **PUF.** After a full power loss each SRAM cell settles to 0 or 1 depending on tiny manufacturing differences. The 256 bits are
   unique per chip, but a few bits flip from boot to boot.
2. **Fuzzy extractor (enrolment, once).** A code-offset construction with an extended BCH code corrects those flips. Enrolment
   produces public *helper data* (stored in the ESP32's flash) and a 256-bit key = HKDF-SHA-256 of the stable response.
3. **Registration, once.** The key is registered with the cloud (over HTTPS). Afterwards the key never crosses the network again.
4. **Authentication, at any time.** The ESP32 rebuilds its key from a fresh SRAM reading + helper data, then:

   | Step | Request | Meaning |
   |---|---|---|
   | 1 | `GET /api/poll` every ~2 s | "anything for me?" (the ESP32 sits behind the router, so the server cannot call it) |
   | 2 | `GET /api/nonce?device_id=ID` | 128-bit random nonce, valid 30 s, single use |
   | 3 | `POST /api/auth` | `HMAC-SHA256(key, "<device_id>:<nonce>")`; the server recomputes it and burns the nonce |
   | 4 | `POST /api/telemetry`, `GET /api/data` | with the 15-minute bearer token from step 3 |

   Five wrong answers lock a device for 5 minutes. An admin can also block, unblock or delete a device.

## What is new in this version

* **HTTPS everywhere.** The server speaks TLS on port 5000; the ESP32 uses HTTPS and **verifies the server** against a CA certificate
  built into its firmware. A fake server on the Wi-Fi cannot impersonate the cloud, and nonces, HMACs, tokens, telemetry, the admin
  token and the registration key are encrypted in transit.
* **Automatic certificates.** On first start `cloud/tls.py` creates a private CA and a server certificate for `localhost` and every
  IP address of the laptop, and writes the CA into `firmware/puf_auth/server_ca.h`. If the laptop's IP changes, the server certificate
  is re-issued at the next start from the **same CA**, so the ESP32 needs **no** re-flashing.
* **Redesigned GUI** (all three pages share `cloud/static/ui.css` and `ui.js`): top navigation, light/dark theme switch, an HTTPS status
  chip, a live 4-step handshake tracker with a nonce countdown bar, toast notifications, click-to-copy for nonces and fingerprints,
  clearer cards, tables and empty states, and a layout that works on phones.
* Security response headers and `Cache-Control: no-store` on API and pages.

## Folder layout

```
README.md
cloud/                       run on the laptop
  server.py                  Flask + SQLite API, serves the pages            (python server.py)
  tls.py                     creates the CA, the server certificate and server_ca.h
  requirements.txt           flask, cryptography
  dashboard.html             /            control center (devices, handshake, events, manual test)
  puf_dashboard.html         /puf         PUF lab (capture, enrol, helper data, Wi-Fi/cloud settings, register)
  device.html                /device/<id> per-device telemetry page
  static/ui.css, ui.js       shared design system
  certs/                     created on first run: ca.crt, ca.key, server.crt, server.key  (never share *.key)
firmware/
  devkit_bridge/devkit_bridge.ino   flash once to the ESP32 DevKit V1 (USB <-> WROOM serial bridge)
  puf_auth/puf_auth.ino             flash to the WROOM-32 (PUF capture + authentication)
  puf_auth/server_ca.h              the cloud's CA certificate (empty placeholder until the server has run once)
```

## Hardware connections (never change after this)

* WROOM TX0 -> DevKit RX2 (GPIO16); DevKit TX2 (GPIO17) -> WROOM RX0 (pin "RX"); WROOM GND -> DevKit GND.
* WROOM powered **only** from the relay output. DevKit GPIO4 stays unconnected.
* DevKit USB and relay USB to the laptop. WROOM USB unplugged (only for flashing).
* If your DevKit has no RX2/TX2 pins: use D25 (receive), D26 (send), D18 (unconnected) and change `RX_PIN`, `TX_PIN`, `IDLE_TX_PIN`
  at the top of `devkit_bridge.ino`.

## Setup

### 1. Start the cloud first (it creates the certificate the firmware needs)
```
cd cloud
pip install -r requirements.txt
python server.py
```
Note the admin token it prints and the line `TLS: wrote the CA into firmware/puf_auth/server_ca.h`.
Allow TCP 5000 in Windows Firewall. Find the laptop's Wi-Fi IP with `ipconfig`.

Open **https://localhost:5000**. Use `localhost`, not the IP: browsers allow serial/USB access only there.
The first visit shows a certificate warning. Either click through, or (better) install the CA once:
click **CA certificate** in the top bar, then
* Windows: `certutil -addstore -user Root puf-auth-ca.crt`
* macOS: double-click the file, add to *Keychain*, set *Always Trust*
* Linux/Chrome: Settings > Privacy > Security > Manage certificates > Authorities > Import

### 2. Flash the boards (once, after step 1)
Close the dashboard first. DevKit: upload `devkit_bridge.ino`. WROOM: relay OFF, WROOM USB in, upload `puf_auth.ino`
(hold BOOT if it says "Connecting...", or pull only the wire on WROOM RX0 during the upload), then unplug the WROOM USB.
`server_ca.h` must be the file written by the server (it is not empty). The IDE needs the ESP32 Arduino core; no extra libraries.

### 3. Enrol (page https://localhost:5000/puf, Chrome or Edge)
1. **1 Connect DevKit serial**, **2 Connect relay**, WROOM power ON. Log: "Mode: capture".
2. Cycles 20, *Auto cold-reboot*, wait for 20 sequences.
3. *Fuzzy extractor* tab: enrollment readings 19, *Enroll & generate key* (success rate 100%).
4. *Download helper data* with "store in ESP32" ticked. Log: "stored".

### 4. Register and go online (one click)
*Wi-Fi & cloud* tab: Wi-Fi name, password, server `https://<laptop IP>:5000`, device ID (`esp32-001`), cloud admin token.
Click **Register in cloud & go online**. The dashboard (1) registers the key in the cloud, (2) sends the settings with mode `run`,
(3) only then marks the WROOM as registered. The WROOM never joins Wi-Fi before step 3.
Then WROOM power OFF, wait 4 s, power ON. Expected log: `PUF: key reproduced` -> `WiFi connected` -> `Cloud: connected, polling` ->
`AUTH OK` -> `Telemetry: sending`.

### 5. Watch it
*Control center* (https://localhost:5000): pick the ESP32 and press **Send GET request**; the tracker walks through the handshake.
*Devices* tab > **Open page** (or `/device/esp32-001`) shows the live telemetry (a simulated temperature; edit `sendTelemetry()` in
`puf_auth.ino` for a real sensor).

## Rules the WROOM follows

* `capture` mode (default): prints the PUF response, Wi-Fi stays off.
* `run` mode: Wi-Fi only if registered = yes **and** the PUF key was rebuilt.
* Storing new helper data clears "registered" (the old cloud key no longer matches): register again.
* If the cloud answers "unknown device" the WROOM clears "registered" and turns Wi-Fi off.

## Configuration (environment variables, all optional)

| Variable | Default | Purpose |
|---|---|---|
| `CLOUD_ADMIN_TOKEN` | generated, saved in `admin_token.txt` | admin password |
| `CLOUD_PORT` | 5000 | port |
| `CLOUD_HTTPS` | 1 | `0` serves plain HTTP (the browser shows a red "not encrypted" chip) |
| `CLOUD_HOSTS` | - | extra host names/IPs for the certificate, comma separated |
| `CLOUD_CERT`, `CLOUD_KEY` | - | use your own certificate (e.g. from mkcert). The ESP32 then needs its CA in `server_ca.h` |
| `CLOUD_DB` | `cloud.db` | database file |

## Troubleshooting

* **ESP32 prints `server not reachable (-1)` / `connection refused`**: wrong address, firewall, or the CA in `server_ca.h` is not the one
  the server uses (for example `certs/` was deleted and re-created): run the server, then re-flash.
* **`WARNING: no CA certificate in server_ca.h`**: the link is encrypted but the server is not verified. Start the server once, re-flash.
* **New IP address**: just restart the server (new certificate, same CA), then update the server address in the dashboard's Wi-Fi & cloud tab.
  Use `CLOUD_HOSTS` if the laptop is reached by a fixed name.
* **Slow polling**: each request makes a TLS handshake (about a second on an ESP32). Raise `POLL_MS` in `puf_auth.ino` if needed.
* Keep `certs/ca.key` and `certs/server.key` private; anyone holding `ca.key` can impersonate the cloud to the ESP32.

## Enrol again later
*Wi-Fi & cloud* tab: mode `capture` -> *Send settings only*, power-cycle, repeat steps 3 and 4 (the cloud asks to replace the old key).

## Security status

Done: TLS with a verified server on the ESP32 side, single-use 30 s nonces, key never re-sent after registration, lockout after 5 failures.

Known limits (not addressed in this version):
* The ESP32 accepts `CFG`/`HELPER` commands over its serial port without a password, so someone with physical access can switch it to
  capture mode and read the PUF response. Flash encryption and secure boot are not enabled.
* Admin endpoints have a single shared token and lockouts are per device, not per source address.
* The server stores each device key in plaintext in `cloud.db` (HMAC needs the shared key); protect that file.
* The fuzzy extractor's helper data reveals part of the response; the usable entropy is at most `k` bits (see the PUF lab, Fuzzy extractor tab).
* The firmware changes were written without a compiler or hardware in the loop: build and test on your boards.

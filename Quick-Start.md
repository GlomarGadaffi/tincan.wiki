# Quick-Start

You are 10 minutes from a working voice call, assuming your cable is not the problem. (It is almost always the cable. Try a different one first. We will wait.)

---

## Prerequisites

- LilyGO T3-S3 MVSRBoard (V1.1 recommended; V1.0 works with older firmware)
- A SIP registrar on your LAN — the reference target is [pocket-dial](https://github.com/GlomarGadaffi/pocket-dial), configured as an open registrar (no auth required)
- A second SIP endpoint registered as extension 102 (a softphone, another tincan, anything)
- ESP-IDF v5.2.1 or v6.0.1 installed if you are building from source
- A USB cable that actually carries data (not just power — see above)

---

## Step 1: Configure Your Credentials

Clone the repository and open `main/poc_config.h`. Every field you need to touch is clearly marked `CHANGE_ME` or has an obvious default:

```c
// Wi-Fi
#define POC_WIFI_SSID        "YourNetworkName"
#define POC_WIFI_PASS        "YourPassword"

// SIP server — the pocket-dial registrar running on your LAN
#define POC_SIP_SERVER_IP    "192.168.1.50"   // replace with your server's IP
#define POC_SIP_SERVER_PORT  5060

// Identities
#define POC_SIP_EXT_SELF     "500"   // tincan registers as this extension
#define POC_SIP_EXT_CALLEE   "102"   // tincan calls this extension on boot
```

There is no runtime configuration UI. No web portal, no Bluetooth provisioning. You edit a header file and flash. This is a proof of concept, and it wears that honestly.

---

## Step 2: Build

```bash
# Set the target (required — the build system does not assume this)
idf.py set-target esp32s3

# Build
idf.py build
```

ESP-IDF v5.2.1 and v6.0.1 are both supported. The `CMakeLists.txt` guards around the component reorganization that happened between those versions. If you are on an intermediate version and something breaks, pin to one of those two.

Expected build output size: approximately 830 KB. The partition table is `SINGLE_APP_LARGE` (1.5 MB factory partition), so you have room.

---

## Step 3: Flash

```bash
idf.py -p /dev/ttyUSB0 flash monitor
# Windows users:
idf.py -p COM3 flash monitor
```

Replace the port with whatever `idf.py` or your OS reports for your board.

**If the board is not detected:** Try holding the BOOT button (IO0) while plugging in. Some boards require manual entry into download mode. And again — try a different cable. The T3-S3 uses USB-C; many USB-C cables are charge-only, which means zero data pins wired, which means the board is invisible to your computer, which means none of this works.

---

## Step 4: Verify

Watch the serial monitor output. A successful boot looks like this:

```
I (512) app: local IP 192.168.1.42 — registering ext 500 with server 192.168.1.50:5060
I (980) app: media loop up — hold PTT (BOOT btn) to talk, release to listen
```

Milestones to watch for, in order:

1. `wifi: connected` — board joined your network
2. SIP REGISTER 200 OK logged — registrar accepted the extension
3. Board buzzes (haptic motor, 150 ms) — call is being placed
4. SIP INVITE 200 OK logged — remote endpoint answered
5. Board buzzes again (60 ms) — media loop is live

Hold the BOOT button and speak. Release it to hear the other side. If you reach step 5 and hear nothing, check the [Troubleshooting](Troubleshooting) page, specifically the audio path section.

---

## Quick Sanity Checklist

- [ ] `POC_WIFI_SSID` and `POC_WIFI_PASS` are correct (case-sensitive)
- [ ] `POC_SIP_SERVER_IP` matches the actual IP of your pocket-dial instance
- [ ] Extension 102 is registered and online before tincan boots (tincan calls immediately on startup)
- [ ] You used a data-capable USB cable
- [ ] You ran `idf.py set-target esp32s3` before building (not just before flashing)

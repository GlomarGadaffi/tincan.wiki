# tincan

> Two cans. One string. Now with Wi-Fi and RFC 3261.

tincan is an ESP32-S3 firmware that turns a LilyGO T3-S3 board into a SIP/RTP voice endpoint — a direct, peer-to-peer phone call between two devices with no cloud, no PBX media relay, and no monthly subscription standing between you and the person on the other end.

The name is not accidental. A tin can phone works because the string carries vibration directly from one can to the other. tincan works because RTP packets travel directly from one endpoint to the other. The SIP server is involved only long enough to exchange addresses — the digital equivalent of tying the string — and then it steps aside. Your voice takes the direct path.

---

## Why Serverless Media Matters (and What It Costs You)

Most VoIP deployments route audio through a media relay: a TURN server, a media proxy, a hosted PBX. That relay adds latency, adds a billing relationship, adds a point of failure, and adds an entity that can inspect or record your call. tincan eliminates all of it. After the INVITE/200 OK handshake completes, audio flows peer-to-peer via RTP, UDP, straight across your LAN.

The tradeoff is honest: peer-to-peer RTP requires both endpoints to be reachable from each other. On a local network this is trivial. Across NAT boundaries or the open internet, you will need additional work (STUN/TURN, ICE, or a VPN). tincan is deliberately scoped to the LAN case. It solves one problem completely rather than solving five problems partially.

---

## What You Can Do With It

- Place a voice call between two tincan devices on the same LAN
- Register as a SIP extension with an open-registrar PBX (the paired [pocket-dial](https://github.com/GlomarGadaffi/pocket-dial) server is the reference target)
- Use the BOOT button as a push-to-talk key for half-duplex conversation
- Get haptic feedback (vibration motor) on call placement and answer
- Build on a clean, readable codebase as a starting point for your own ESP32 SIP work

---

## Hardware Variants at a Glance

| Feature | V1.0 | V1.1 |
|---|---|---|
| Microphone | MSM261 (I2S standard) | MP34DT05-A (PDM MEMS) |
| I2S mic mode | `i2s_channel_init_std_mode` | PDM RX mode |
| Mic bus | BCLK IO47 / WS IO15 / DATA IO48 | CLK IO15 / DATA IO48 |
| Speaker amp | MAX98357A | MAX98357A (same) |
| Speaker bus | I2S0 | I2S1 (I2S0 taken by PDM mic) |
| Current firmware | See git history | Main branch |

V1.1 is the primary target. V1.0 support lives in git history and is documented on the Hardware page.

---

## Audio at a Glance

G.711 mu-law (PCMU), 8 kHz mono, 20 ms frames. The PDM mic captures at 16 kHz and the firmware decimates 2:1 on the way out. The speaker gets raw PCM from the network, decoded from mu-law. The codec choice is intentional: PCMU is payload type 0, universally supported, and needs no library beyond a lookup table.

---

## Wiki Navigation

| Page | What It Covers |
|---|---|
| [Quick-Start](Quick-Start) | Flash prebuilt firmware, configure credentials, build from source |
| [Hardware](Hardware) | Pin map, I2S wiring, audio signal chain, V1.0 vs V1.1 detail |
| [Architecture](Architecture) | Boot sequence, media loop, SIP flow, the thread_local footgun |
| [Troubleshooting](Troubleshooting) | WiFi, SIP, audio, build, and flash problems |
| [Roadmap and Known Issues](Roadmap-and-Known-Issues) | What works, what is flaky, what is coming |

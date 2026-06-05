# Roadmap and Known Issues

tincan's README describes itself as "a validated proof-of-concept." That is accurate. It makes a real call with real intelligible audio. It also has real known limitations, documented here without euphemism.

---

## State Table

| Feature | Status |
|---|---|
| SIP REGISTER (no auth) | Working |
| SIP INVITE (outbound only) | Working |
| Peer-to-peer RTP audio | Working |
| G.711 mu-law encode/decode | Working |
| Push-to-talk half-duplex | Working |
| Haptic feedback (motor) | Working |
| Wi-Fi STA connectivity | Working |
| Inbound call handling (answer) | Not implemented |
| Digest authentication (RFC 3261 S22) | Not implemented |
| Jitter buffer | Not implemented |
| Acoustic echo cancellation | Not implemented |
| Full-duplex audio | Not implemented |
| ESPHome external component | Not implemented |
| OLED display | Not implemented |
| Dial-on-button (vs. auto-dial) | Not implemented |
| NAT traversal (STUN/ICE) | Not implemented |

---

## Known Issues

### 1. Auto-dial on boot with no way to cancel

tincan calls extension 102 immediately after registration. There is no idle state, no dial-on-button, no way to place a different call. If extension 102 is offline, the firmware logs an error and halts until reset.

**Workaround:** Ensure extension 102 is registered before powering on tincan. The roadmap item for dial-on-button addresses this.

### 2. Single call per boot cycle

After a call ends (peer sends BYE), the firmware enters an idle loop. To place another call, reset the board.

**Workaround:** Press the RST button or cycle power.

### 3. No jitter buffer — congested LANs produce choppy audio

RTP packets are played out immediately as received. On a quiet LAN this is fine. On a congested network or any network with variable latency, packets arrive out of order or late and the audio sounds choppy.

**Workaround:** Use on a quiet LAN. Reduce competing traffic during calls. The adaptive jitter buffer is the highest-priority roadmap item.

### 4. No digest authentication

Pointing tincan at a production PBX (Asterisk, FreePBX, 3CX) will result in a 401 Unauthorized response to REGISTER, which tincan cannot handle. Only open registrars (pocket-dial in default configuration) work.

**Workaround:** Run pocket-dial as the registrar, configured without authentication.

### 5. V1.0 support requires source modification

V1.0 hardware (MSM261 I2S mic) requires `i2s_channel_init_std_mode` and different pin assignments. The main branch targets V1.1 only. V1.0 configuration exists in git history but is not maintained in the current codebase.

**Workaround:** Check out the V1.0 configuration from git history. A board abstraction layer that selects configuration at build time is on the roadmap.

### 6. thread_local variables in dependencies will crash the system

Any C++ library that uses `thread_local` with a large type (more than approximately 1 KB of state) will overflow system task stacks on ESP-IDF and cause a boot crash. This is not obvious from the library's API. The Mersenne Twister in the original IDGen was 2.5 KB and caused exactly this failure.

**Workaround:** Audit all dependencies for `thread_local` usage. Replace with `esp_random()` for randomness or task-local variables for per-task state. See the Architecture page for the full explanation.

---

## Roadmap

Items are ordered by rough priority. "Priority" here means "most useful relative to implementation complexity."

| Priority | Item | Notes |
|---|---|---|
| 1 | Adaptive jitter buffer | Most impactful audio quality improvement; needed for any real-world use |
| 2 | Digest authentication (RFC 3261 S22) | Required to work with any production PBX |
| 3 | Inbound call handling | Answer incoming INVITEs; currently tincan can only originate |
| 4 | Dial-on-button | Hold PTT to initiate a call rather than auto-dialing on boot |
| 5 | Multi-call / idle state | Support placing a second call without resetting the board |
| 6 | Acoustic echo cancellation | Required for full-duplex; ESP32-S3 has DSP instructions that make this feasible |
| 7 | Full-duplex audio | Depends on AEC; hardware already supports simultaneous I2S RX and TX |
| 8 | Board abstraction layer | Clean V1.0 / V1.1 selection at build time rather than in git history |
| 9 | OLED display support | Show call state, peer extension, signal quality on the onboard display |
| 10 | ESPHome external component | The original motivation (esphome/feature-requests#3112); packages tincan as an ESPHome component for no-code integration |

The ESPHome component is the end goal. Everything above it on the list is a prerequisite for shipping something that belongs in a home automation platform rather than a proof-of-concept repository.

---

The tin can phone is on the string. The string is taut. These are the places where the string still needs work.

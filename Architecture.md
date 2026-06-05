# Architecture

tincan is a proof of concept that makes deliberate, documented tradeoffs. Understanding those tradeoffs is more useful than a component diagram.

---

## Design Philosophy

The guiding constraint is: **no infrastructure in the media path**. A SIP registrar is used for signaling — the digital equivalent of a telephone exchange that connects your call and then hangs up. Once the INVITE/200 OK exchange completes and both endpoints know each other's IP addresses, the registrar is irrelevant. RTP audio travels directly between the two devices.

This is the tin can phone model: the string carries vibration straight from one can to the other. The exchange that connected the call is not on the string.

Consequences of this choice:
- Zero added latency from a media relay
- No media relay to operate, secure, or pay for
- Requires both endpoints to be mutually reachable (works trivially on a LAN; requires work across NAT)

---

## Boot Sequence

```
nvs_flash_init()
gpio_init()        <- motor off, PTT pull-up enabled
audio_init()       <- I2S0 (PDM mic) + I2S1 (speaker) + enable pins
wifi_sta_connect() <- blocks until DHCP lease acquired
SipUac::registerExt()  <- REGISTER -> 200 OK (or fatal return)
motor_buzz(150 ms) <- "actuation" haptic: call is being placed
SipUac::placeCall()    <- INVITE -> 180 Ringing -> 200 OK -> ACK
                          SipRemoteMedia filled with peer's RTP IP:port
bind(rtp_sock, port 4000)
audio_amp_enable(true)
media_loop()       <- runs until peer sends BYE
audio_amp_enable(false)
motor_buzz(120 ms) <- call-ended haptic
idle loop
```

The audio hardware initializes before the Wi-Fi join. This is intentional: it validates the I2S buses and logs any hardware faults before the blocking network call, making boot failures easier to diagnose.

---

## Media Loop Pseudocode

```c
for (;;) {
    if (uac.checkHangup())   // non-blocking: did a BYE arrive?
        return;

    if (ptt_button_pressed) {
        samples = audio_read_mic(pcm, 160);     // blocks ~20 ms (I2S pacing)
        g711_ulaw_encode(pcm, ulaw, samples);
        rtp_send(ulaw, samples, dst_ip, dst_port);
    } else {
        n = recvfrom(rtp_sock, pkt, ...);       // 20 ms timeout
        if (n > RTP_HEADER_LEN) {
            g711_ulaw_decode(pkt + RTP_HDR, pcm, n - RTP_HDR);
            audio_write_spk(pcm, samples);
        } else {
            audio_write_spk(silence, 160);      // prevents I2S DMA looping last buffer
        }
    }
}
```

The loop is paced entirely by I2S DMA. `audio_read_mic()` blocks for approximately 20 ms waiting for the I2S buffer to fill. The receive timeout on the RTP socket is also 20 ms, matching the frame period. No explicit `vTaskDelay` is used in the hot path.

---

## SIP Signaling Flow

```
tincan                        SIP Server (pocket-dial)         Remote endpoint (ext 102)
  |                                   |                                |
  |-- REGISTER sip:500@server:5060 -->|                                |
  |<- 200 OK -------------------------|                                |
  |                                   |                                |
  |-- INVITE sip:102@server:5060 ---->|                                |
  |                                   |-- INVITE sip:102@... -------->|
  |                                   |<- 180 Ringing ----------------|
  |<- 180 Ringing ------------------- |                                |
  |                                   |<- 200 OK (SDP: ip=X, port=Y) -|
  |<- 200 OK (SDP: ip=X, port=Y) ----|                                |
  |-- ACK ---------------------------->|                               |
  |                                   |                                |
  |<====== RTP audio: direct UDP to X:Y =============================>|
  |                                   |                                |
  |<- BYE ----------------------------|                                |
  |-- 200 OK ------------------------->|                               |
```

The SDP in the 200 OK carries the remote endpoint's own IP and RTP port. tincan reads this with `SipSdpMessage` and points its UDP socket directly at that address. The server never touches media.

---

## Task Architecture

tincan runs on `app_main`, which executes on CPU0. There are no additional application tasks. FreeRTOS tick rate is set to 1000 Hz (1 ms resolution) for precise 20 ms RTP frame pacing. The main task stack is 8192 bytes.

System tasks (idle, IPC, timer) run at their default stack sizes. This matters — see the footgun below.

---

## THE thread_local FOOTGUN

> This section has the capslock because this bug caused real crashes and the explanation matters.

The original SIP ID generator used `thread_local std::mt19937` — a thread-local Mersenne Twister random number generator. This seems harmless. It is not.

**What ESP-IDF does with thread_local:** When ESP-IDF creates any FreeRTOS task, it copies the entire TLS (Thread Local Storage) template into that task's stack. Every task — including the idle task (~1.5 KB stack), the IPC tasks (~1.3 KB stack), and any other small system task — gets a copy of every `thread_local` variable in the binary, whether or not that task ever calls the code that uses those variables.

`std::mt19937` has an internal state of approximately 2.5 KB.

**What happens next:** The TLS copy overflows the small system task stacks. FreeRTOS stack overflow detection fills overflowed regions with `0xa5a5a5a5`. When the scheduler next context-switches to the corrupted task, it dereferences what used to be the task's return address — which is now `0xa5a5a5a5`. The CPU faults. The board panics at boot, before `app_main` has done anything useful.

**The symptom:** Boot crash, often a LoadProhibited or StoreProhibited fault, immediately after the FreeRTOS scheduler starts. The stack trace points into the scheduler itself, which feels like a FreeRTOS bug. It is not a FreeRTOS bug.

**The fix in tincan:**

```cpp
// IDGen.hpp — before the fix (do not do this on ESP-IDF):
thread_local std::mt19937 rng{std::random_device{}()};
uint32_t r = rng();

// IDGen.hpp — after the fix:
#if defined(ESP_PLATFORM)
    uint32_t r = esp_random();   // hardware RNG: no TLS, no state, thread-safe
#else
    thread_local std::mt19937 rng{std::random_device{}()};
    uint32_t r = rng();
#endif
```

**The general rule:** On ESP-IDF, treat `thread_local` as if it costs stack space in every task in the system, not just the task that uses it. If the aggregate TLS size of your binary exceeds the stack of your smallest system task, you will corrupt memory at boot. Use `esp_random()` for randomness, static globals with a mutex for shared state, and task-local variables on the stack for per-task state.

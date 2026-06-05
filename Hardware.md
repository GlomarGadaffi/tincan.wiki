# Hardware

The LilyGO T3-S3 MVSRBoard is a compact development board built around the ESP32-S3 dual-core Xtensa LX7 at 240 MHz, with 4 MB flash and QSPI PSRAM (present but unused by this firmware). It ships in two hardware revisions that differ primarily in the microphone component — a difference that cascades into I2S bus allocation.

---

## V1.0 vs V1.1 Comparison

| Attribute | V1.0 | V1.1 |
|---|---|---|
| Microphone IC | MSM261 | MP34DT05-A |
| Mic interface | I2S standard (3-wire: BCLK/WS/DATA) | PDM (2-wire: CLK/DATA) |
| Mic I2S port | I2S0 | I2S0 (PDM RX is hardware-locked to I2S0 on ESP32-S3) |
| Mic init function | `i2s_channel_init_std_mode` | `i2s_channel_init_pdm_rx_mode` |
| Mic BCLK pin | IO47 | N/A (PDM has no bit clock) |
| Mic WS/CLK pin | IO15 | IO15 |
| Mic DATA pin | IO48 | IO48 |
| Speaker I2S port | I2S0 | I2S1 (I2S0 occupied by PDM mic) |
| Speaker amp IC | MAX98357A | MAX98357A |
| Main firmware branch | git history | main |

The practical consequence: V1.1 uses both I2S controllers simultaneously. The PDM microphone occupies I2S0 (hardware constraint — the ESP32-S3's PDM RX peripheral is only routed to I2S0). The speaker amplifier therefore moves to I2S1. This is not a limitation; it is full-duplex capable at the hardware level. The current firmware runs half-duplex push-to-talk, but the wiring supports simultaneous capture and playback.

---

## GPIO Pin Map (V1.1)

### Microphone — MP34DT05-A PDM MEMS (I2S0)

| Signal | GPIO | Direction | Notes |
|---|---|---|---|
| PDM CLK | IO15 | Output | Clock to mic |
| PDM DATA | IO48 | Input | 1-bit PDM data from mic |
| MIC EN | IO35 | Output | Drive HIGH to power mic |

### Speaker — MAX98357A Class-D Amplifier (I2S1)

| Signal | GPIO | Direction | Notes |
|---|---|---|---|
| BCLK | IO40 | Output | Bit clock |
| LRCLK (WS) | IO41 | Output | Word select / frame sync |
| DIN | IO39 | Output | Audio data to amp |
| SD_MODE | IO38 | Output | Drive HIGH to enable; default gain = 9 dB |

### Peripherals

| Signal | GPIO | Direction | Notes |
|---|---|---|---|
| Vibration motor | IO46 | Output | PWM or GPIO; active HIGH |
| PTT button | IO0 | Input | BOOT button; LOW when pressed; pull-up enabled |
| OLED SDA | IO18 | I/O | Available; not used by firmware |
| OLED SCL | IO17 | Output | Available; not used by firmware |

---

## Audio Signal Chain (Block Diagram)

```
TALK path (PTT held):

  [MP34DT05-A PDM mic]
       |  1-bit PDM @ 16 kHz
       v
  [ESP32-S3 I2S0 PDM RX]
       |  16-bit PCM @ 16 kHz
       v
  [2:1 decimation in firmware]
       |  16-bit PCM @ 8 kHz, 160 samples / 20 ms frame
       v
  [g711_ulaw_encode_buf()]
       |  8-bit mu-law, 160 bytes / frame
       v
  [RTP header prepend + sendto()]
       |  UDP packet -> peer IP:4000
       v
  [Network / LAN]


LISTEN path (PTT released):

  [Network / LAN]
       |  UDP packet from peer IP:4000
       v
  [recvfrom() + 20 ms timeout]
       |  RTP packet
       v
  [g711_ulaw_decode_buf()]
       |  16-bit PCM @ 8 kHz, 160 samples
       v
  [ESP32-S3 I2S1 standard TX]
       |  I2S frames @ 8 kHz
       v
  [MAX98357A class-D amp]
       |  analog audio, 9 dB gain
       v
  [Speaker]
```

---

## Why Two I2S Controllers?

The ESP32-S3 has two I2S peripheral controllers: I2S0 and I2S1. On V1.1, they are both in use simultaneously:

- **I2S0** runs in PDM RX mode to capture from the MP34DT05-A microphone. The PDM interface is hardware-constrained to I2S0 — this is not a software choice, it is a silicon routing decision by Espressif. You cannot move it to I2S1.
- **I2S1** runs in standard TX mode to drive the MAX98357A speaker amplifier. It was on I2S0 in V1.0 (when the mic used the standard I2S interface on a separate port), but had to move when the PDM mic claimed I2S0 in V1.1.

The result is that the hardware is wired for full simultaneous capture and playback. The current firmware uses half-duplex push-to-talk because acoustic echo cancellation (AEC) is not yet implemented — running full-duplex without AEC produces a feedback loop. AEC is on the roadmap.

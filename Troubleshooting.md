# Troubleshooting

Problems with tincan fall into four categories: it will not connect, it will not register, it will not produce audio, or it will not build. This page works through each.

---

## Boot and Connectivity

### Board does not appear as a serial port

Almost certainly the cable. USB-C cables that are charge-only have no data lines. Try a different cable. If you have a USB multimeter or cable tester, verify D+ and D- continuity.

If the cable is confirmed good, the board may need to be put into download mode manually: hold the BOOT button (IO0), press and release the RST button, then release BOOT. Try the flash command again.

### Wi-Fi fails to connect

```
E (5000) wifi: no ssid/password found
```
or just a long hang with no "connected" log.

- Verify `POC_WIFI_SSID` and `POC_WIFI_PASS` in `poc_config.h`. Both are case-sensitive.
- The ESP32-S3 supports 2.4 GHz only. A 5 GHz-only SSID will never be found.
- WPA3-only networks may not be supported by the IDF version you are using. Try WPA2/WPA3 mixed mode on your router.
- If you see `DISCONNECT reason=202`, the password is wrong.

---

## SIP Registration

### Registration fails with no response

```
E (8000) app: registration failed — check server IP and network
```

The REGISTER request was sent but nothing came back within the timeout.

- Confirm `POC_SIP_SERVER_IP` is the actual IP of your pocket-dial instance. Run `ip addr` or check your router's DHCP table.
- Confirm the SIP server is running and listening on UDP port 5060: `nc -zu <server-ip> 5060`.
- Check that no firewall on the server host blocks UDP 5060.
- Confirm the tincan board got a DHCP address (logged as `local IP x.x.x.x` before the REGISTER attempt).

### Registration gets 401 or 403

pocket-dial is configured as an open registrar. A 401 means it is demanding authentication that tincan does not implement. Check your pocket-dial configuration — it should not challenge extensions on the trusted LAN. If you are pointing tincan at a different PBX (FreePBX, Asterisk), digest authentication is required and not yet implemented in tincan. See the Roadmap page.

---

## Audio

### No audio output at all

1. Confirm SD_MODE (IO38) is being driven HIGH. `audio_amp_enable(true)` is called after the call connects. If you see the 200 OK log but no audio, add a `gpio_get_level(MVSR_SPK_SD_MODE)` check.
2. Confirm I2S1 initialized without error. Look for `E (xxx) i2s` lines in the boot log.
3. Measure IO38: it should be high during an active call. If it is low, the amp is muted.
4. The MAX98357A requires a valid I2S clock to produce output even for silence. If BCLK (IO40) is not toggling, the amp will not output anything.

### Audio plays correctly once, then loops/repeats

Classic I2S DMA behavior: when no new data is written to the DMA buffer, the hardware loops the last buffer. tincan explicitly writes a silence buffer when no RTP arrives in the listen window:

```c
audio_write_spk(silence, POC_FRAME_SAMPLES);
```

If you are hearing looping audio, the silence fill is not executing. Check that `recvfrom` is returning with `n <= RTP_HEADER_LEN` and the else branch is reached.

### Echo on the remote end

tincan is half-duplex. When you hold PTT, the speaker is conceptually idle (no RTP is being received and played). If the remote end reports echo, the amp may still be active. Verify that `audio_amp_enable(false)` is called when transitioning to the TALK state, or simply confirm the hardware half-duplex switch works as expected.

### Microphone produces no signal / other side hears silence

- Confirm MIC EN (IO35) is driven HIGH. `audio_mic_enable(true)` should be called during `audio_init()`.
- For V1.1: confirm I2S0 is in PDM RX mode, not standard mode. V1.0 firmware on V1.1 hardware will produce garbage or silence.
- Check PDM CLK (IO15) with an oscilloscope or logic analyzer. No clock = no data.

### Audio is distorted or sounds like noise

On V1.1, the PDM mic captures at 16 kHz and firmware decimates 2:1 to 8 kHz. If `POC_MIC_CAPTURE_HZ` and `POC_MIC_DECIMATE` are inconsistent with the actual I2S clock configured in `audio_io.c`, the decimation ratio will be wrong and the audio will sound pitched or corrupted.

---

## Build Failures

### `CMake Error: Unknown component`

The component organization changed between ESP-IDF v5.x and v6.x. The `CMakeLists.txt` has guards for this. If you are on a version between v5.2.1 and v6.0.1 (such as v5.3 or v5.4), the guards may not match exactly. Pin to v5.2.1 or v6.0.1.

### `Partition table does not fit`

If you have changed the partition table from the default, the 830 KB image requires at least a 1.5 MB app partition. The `sdkconfig.defaults` specifies `CONFIG_PARTITION_TABLE_SINGLE_APP_LARGE=y`. If you overrode this or are using a custom partition CSV, restore the large app partition.

### `CONFIG_COMPILER_CXX_EXCEPTIONS not set`

The vendored SIP parser uses C++ exceptions. The `sdkconfig.defaults` enables them. If you ran `idf.py menuconfig` and disabled exceptions, re-enable `CONFIG_COMPILER_CXX_EXCEPTIONS` or restore `sdkconfig.defaults`.

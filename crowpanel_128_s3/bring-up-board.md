# Elecrow CrowPanel 1.28" ESP32-S3 Bring-Up Guide (OmniPython)

Reproducible cold-start guide for building firmware, flashing, installing OmniPython packages, deploying the board contract, and verifying hardware on the **Elecrow CrowPanel 1.28" ESP32-S3 rotary display** (`240x240` GC9A01 LCD + CST816D touch + rotary encoder + 5 WS2812 bezel LEDs).

## Reference Notes

- **Firmware freeze list:** In MicroPython builds, "freezing" compiles Python modules directly into the firmware image so they exist on boot without copying files to flash. Your `--modules all` flag in `build_mp.py` handles bulk module inclusion at build time, so you do not need a separate manual freeze list unless you specifically want extra files baked into the image.
- **`esptool` flags:** Use hyphenated subcommands (`erase-flash`, `write-flash`). You do not need `--baud` (defaults to `esptool`'s standard rate) or `-z` (compression).
- **`mpremote` port selection:** Auto-connect (`mpremote ...`) is the default. Only pass `connect <port>` if multiple serial boards are attached at once.
- **`tft_config` boundary:** Treat `tft_config.py` as a demo-side helper, not part of `board_config.py` or `board_peripherals.py`.

## Hardware Pinout Summary

- **Display power / backlight:** Power `GPIO 1` (`power_on_high=True`), backlight `GPIO 46` (`backlight_on_high=True`)
- **GC9A01 SPI bus:** SPI ID `2`, SCLK `10`, MOSI `11`, MISO `-1`, DC `3`, CS `9`, RST `14` (`reset_high=False`)
- **CST816D touch I2C:** I2C `0`, SDA `6`, SCL `7`, INT `5`, RST `13` (reset pulse: 20 ms low, 100 ms high), address `0x15`
- **Rotary encoder & switch:** A `45`, B `42`, switch `41` (active-low with pull-up)
- **WS2812 bezel LEDs:** `GPIO 48` (5 LEDs)

## Step-by-Step Bring-Up

### 1. Get `omnipython-builds` and host tools

```bash
pip install --user esptool mpremote
curl -fsSL https://omnipython.org/install.sh | sh
```

- **Verification:** `omnipython-builds` exists on disk and contains `build_mp.py`; `esptool --help` and `mpremote --version` succeed.

### 2. Build the ESP32-S3 firmware

```bash
cd omnipython-builds
./build_mp.py --port esp32 --board ESP32_GENERIC_S3 --variant SPIRAM_OCT --flash 16MB --modules all
```

- **Verification:** Exits `0` and produces the `ESP32_GENERIC_S3` (`SPIRAM_OCT`, 16 MB) firmware image(s).

### 3. Erase and flash the chip

If the board does not auto-enter bootloader mode, hold **BOOT**, tap **RESET**, and release **BOOT**.

```bash
esptool --chip esp32s3 erase-flash
esptool --chip esp32s3 write-flash 0x0 path/to/firmware.bin
```

*(If your build outputs multiple partition binaries instead of a single image at `0x0`, pass each `offset file.bin` pair reported by the build.)*

- **Verification:** `esptool` completes without errors and verifies the flash write.

### 4. Confirm `mpremote` auto-connect and REPL boot

```bash
mpremote exec "import os, gc; print(os.uname()); print(gc.mem_free())"
```

- **Verification:** Prints the ESP32-S3 `uname` tuple and available heap without hanging or resetting.

### 5. Connect the board to Wi-Fi

Bring up 2.4 GHz station mode so `omip` can download packages:

```bash
mpremote exec "import network, time; w=network.WLAN(network.STA_IF); w.active(True); w.connect('SSID','PASSWORD'); [time.sleep(0.5) for _ in range(30) if not w.isconnected()]; print(w.ifconfig())"
```

- **Verification:** Prints a non-`0.0.0.0` IP address.

### 6. Install OmniPython, `displaydev`, drivers, and audit missing modules

```bash
mpremote exec "import omip; [omip.install(p) for p in ('omnipython', 'displaydev', 'gc9a01', 'cst8xx')]"
mpremote exec "for m in ('boarddev','displaydev','gc9a01','cst8xx','appdev','pygraphics','palettes','tft_text'):
    try:
        __import__(m); print('OK', m)
    except Exception as e:
        print('MISS', m, repr(e))"
```

If any `MISS` lines appear, install the corresponding `omip` package (or copy the needed helper module) and re-run the audit.

- **Verification:** Every audited module prints `OK` with zero `MISS` lines.

### 7. Deploy `manifest.py`, `board_config.py`, and `board_peripherals.py`

```bash
mpremote cp manifest.py board_config.py board_peripherals.py :
mpremote soft-reset
```

- **Verification:** `mpremote exec "import board_config, board_peripherals"` succeeds with no import errors.

### 8. Verify `board_config.py` settings and hardware

Verify the active settings defined in `board_config.py` (`mirrored=True`, `bgr=True`, `invert=True`, `reverse_bytes_in_word=True` on `display_drv`, and `swap_bytes=False` on `SPIBus` where applicable) along with touch, encoder pins (`45`, `42`, `41`), and the 5 bezel LEDs (`GPIO 48`):

```bash
mpremote exec "import board_config as bc; d=bc.display_drv; print(d.width, d.height, d.rotation, d.mirrored); print('fingers:', bc.touch_fingers())"
mpremote exec "from machine import Pin; from neopixel import NeoPixel; np=NeoPixel(Pin(48, Pin.OUT), 5); np.fill((0,8,0)); np.write()"
```

- **Verification:** Display output reads left-to-right (not mirrored), `touch_fingers()` changes on touch, encoder pins read cleanly, and all 5 bezel LEDs illuminate.

### 9. Test with unmodified OmniPython demo files

Copy a provided demo plus any helper module it explicitly requires (for example, `tft_config.py` when requested by that demo) to the board, then import from flash:

```bash
mpremote cp path/to/demo.py path/to/needed_helper.py :
mpremote exec "import demo"
```

- **Verification:** Standard demos run without altering `board_config.py`. Note that demos relying on hardware vertical scroll across rotations (such as `feathers.py` + `tft_config.py`, where `FEATHERS = TALL` forces `rotation=90` on a `240x240` display) can exhibit a `GC9A01` `rotation=0` vs. `rotation=90` `vscsad` scroll quirk compared with the web workbench.

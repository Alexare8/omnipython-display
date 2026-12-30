## Summary
On an Elecrow CrowPanel 1.28" ESP32-S3 (`240x240` GC9A01, `ESP32_GENERIC_S3`, `SPIRAM_OCT`, 16 MB flash), hardware vertical scrolling (`vscrdef` / `vscsad`) behaves differently at `rotation=0` vs. `rotation=90` and does not match the OmniPython web workbench when running unmodified `examples/feathers.py` with `tft_config.py`.

## Environment
- **Board:** Elecrow CrowPanel 1.28" ESP32-S3 rotary display (`240x240` GC9A01 LCD, CST816D touch @ `0x15`, `SPIBus` `swap_bytes=False`)
- **Firmware build:** `build_mp.py --port esp32 --board ESP32_GENERIC_S3 --variant SPIRAM_OCT --flash 16MB --modules all`
- **Display flags:** `mirrored=True`, `bgr=True`, `invert=True`, `reverse_bytes_in_word=True`
- **Driver internals:** `vscrdef` and `vscsad` are bound methods; `_width=240`, `_height=240`, `_colstart=0`, `_rowstart=0`

## Reproduction
1. Draw a bar and call `vscrdef(0, 240, 0)` + `vscsad(y)` across `0..240`:
   - `rotation=0`: vertical bar does not scroll.
   - `rotation=90`: horizontal bar wraps vertically once, then settles back near center.
2. Run unmodified `examples/feathers.py` with `tft_config.py` (where `FEATHERS = TALL` sets `rotation=90` on a `240x240` display):
   - Output scrolls left instead of up, accompanied by a slow wipe transition down the screen alongside normal drawing.
   - Same demo/helper works as expected in the OmniPython web workbench with a simulated `240x240` round screen.

## Expected vs. Actual
- **Expected:** Consistent scroll behavior across orientations and parity with the `240x240` round workbench simulator.
- **Actual:** `vscsad` is rotation-sensitive on physical `GC9A01` silicon (`rotation=0` no-op, `rotation=90` single wrap/settle), causing sideways motion and a wipe seam in `feathers.py`.

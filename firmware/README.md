# Prebuilt firmware

Hybrid **companion** only (BLE + USB + WiFi Mode).

- **MeshCore pin:** `companion-v1.19.0`
- **Build stamp:** `v1.19.0-overlay-9c7d6de`
- **Build date:** 19-Dec-2026

| File | Use |
|------|-----|
| `m5stack_unit_c6l_companion-v1.19.0-overlay.bin` | App update @ `0x10000` |
| `m5stack_unit_c6l_companion-v1.19.0-overlay-merged.bin` | Full flash @ `0x0` |

Flash with `../scripts/flash.sh`.

**WiFi:** this prebuilt has no baked-in SSID. Rebuild with `-D WIFI_SSID=...` / `-D WIFI_PWD=...` (see docs).

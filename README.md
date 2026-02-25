# sonoff-dw2-local

> ⚠️ **Work in Progress** — This project is currently under active development.
> Expect breaking changes and incomplete documentation.

Local proxy server for Sonoff DW2-WiFi door/window sensors —
no cloud, no eWeLink, full control via MQTT.

---

## What it does

Intercepts the Sonoff DW2-WiFi WebSocket communication and publishes
sensor states to a local MQTT broker. No eWeLink account, no cloud, no phone home.

**Published MQTT Topics:**

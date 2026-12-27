# Simple Clock Card

[![Home Assistant Marketplace](https://img.shields.io/badge/Home%20Assistant-Marketplace-41BDF5.svg)](https://github.com/hacs/default)
[![Release](https://img.shields.io/github/v/release/Lean724/simple-clock?color=green)](https://github.com/Lean724/simple-clock/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A clean, modern **digital clock, date, and status card** for Home Assistant dashboards. Make it bold on a wall panel, or go completely transparent to float effortlessly over your favorite wallpaper—configured **100% from the visual editor**, with zero YAML required.

![Simple Clock Card Preview](images/preview.png)

### Transparent & Floating Mode
Blend the clock directly into any background with 0% opacity, optional frosted-glass blur, and hidden borders:

![Transparent Card Preview](images/transparent-preview.jpg)

---

## What You Can Do

- **Style It Your Way:** Adjust 12h/24h format, optional seconds (inline, superscript, or subscript), blinking colon, font weight, alignment, spacing, and custom colors—all with live visual sliders.
- **Float Over Wallpapers:** Lower background opacity down to `0%`, add subtle glassmorphism blur, and hide borders or shadows for a sleek lock-screen look.
- **Add Up to 3 Interactive Status Chips:** Display temperature, humidity, weather attributes, alarm state, or any sensor above or below the clock. Customize each chip's icon, color, and unit—and tap, double-tap, or hold any chip independently from the card itself.
- **Natural Localized Dates:** Choose short, long, or combined date formats with authentic weekday and month grammar in your language—or display a **custom timezone** for remote work and travel.
- **Full Card Actions & Sections Support:** Assign tap, double-tap, and hold actions to the entire card and resize it seamlessly inside Home Assistant **Sections** dashboards.

<!-- ha-marketplace:exclude-start -->
---

## Installation

### Home Assistant Marketplace (Recommended)

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=Lean724&repository=simple-clock&category=plugin)

1. In Home Assistant, open **Settings → Marketplace** *(or **HACS** on older versions)*.
2. Search for **Simple Clock Card** and click **Install** *(or **Download**)*.
3. Reload your browser or dashboard resources when prompted, then add **Simple Clock Card** from the visual card picker.

<details>
<summary>Manual Installation</summary>

1. Download `simple-clock-card.js` from the [Releases](https://github.com/Lean724/simple-clock/releases) page.
2. Copy it into `<config>/www/simple-clock-card.js`.
3. Go to **Settings → Dashboards → Resources → Add Resource**:
   - **URL:** `/local/simple-clock-card.js`
   - **Resource type:** `JavaScript Module`
4. Refresh your browser.

</details>
<!-- ha-marketplace:exclude-end -->

---

## Dashboard Ideas

- **Wallpanel Hero Header:** Float a transparent clock over a live photo or scenic wallpaper with outdoor temperature, indoor humidity, and alarm status right underneath.
- **Bedside Nightstand Display:** Dimmed typography on a dark background with tap-to-toggle bedroom lights and a quick morning alarm chip.
- **World Clock for Remote Teams:** Place two compact clocks side by side using custom IANA timezones (e.g. `America/New_York` and `Europe/Madrid`).

<details>
<summary>Example YAML: Transparent Floating Clock with Status Chips</summary>

```yaml
type: custom:simple-clock-card
time_format: "24"
show_seconds: false
show_date: true
date_format: long
background_opacity: 0
hide_border: true
hide_shadow: true
entities:
  - entity: weather.home
    attribute: temperature
    icon: mdi:thermometer
    unit: "°C"
  - entity: sensor.living_room_humidity
    icon: mdi:water-percent
    unit: "%"
```

</details>

---

## Supported Languages

Automatically follows your Home Assistant language (or choose manually) across **10 languages**:
English (`en`), Español (`es`), 简体中文 (`zh-Hans`), Deutsch (`de`), Italiano (`it`), Français (`fr`), Português (`pt` / `pt-BR`), Русский (`ru`), Polski (`pl`), and Nederlands (`nl`).

## License

MIT License — see [LICENSE](LICENSE).

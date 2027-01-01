# Tempest LightMap Card

[![Validate](https://github.com/trevnologies/ha-tempest-lightmap-card/actions/workflows/validate.yml/badge.svg)](https://github.com/trevnologies/ha-tempest-lightmap-card/actions/workflows/validate.yml)

A full-width Home Assistant dashboard card for a Tempest weather station:
current conditions, a 12-hour and 10-day forecast, humidity and wind dials,
precipitation/UV/rain/wind scales, 24-hour temperature, wind and pressure
charts, 30 days of daily rainfall and a temperature bar.

![Tempest LightMap Card on a desktop dashboard](https://raw.githubusercontent.com/trevnologies/ha-tempest-lightmap-card/main/images/card-desktop.png)

- **Works with no configuration.** The card finds your Tempest weather entity
  and all of its sensors on its own.
- **Visual editor** for the title, layout, scales, thresholds and entities.
- **Follows your units.** Temperature, wind and pressure use each sensor's
  unit; rain follows your Home Assistant unit system (inches or millimetres).
- **Tap anything for details.** Every value opens Home Assistant's standard
  entity dialog with its history, attributes and settings.
- **Phone-friendly forecast.** On a narrow card the *Next 12 hours* panel shows
  six hours at a time; swipe left or right for the rest.
- **Single dependency-free JavaScript module.** No other custom cards,
  card-mod or build step.

<table>
  <tr>
    <th>On a phone</th>
    <th>Visual editor</th>
  </tr>
  <tr>
    <td valign="top"><img src="https://raw.githubusercontent.com/trevnologies/ha-tempest-lightmap-card/main/images/card-mobile.png" width="300" alt="The card on a phone, with panels stacked in one column"></td>
    <td valign="top"><img src="https://raw.githubusercontent.com/trevnologies/ha-tempest-lightmap-card/main/images/editor.png" width="300" alt="The visual editor: title, layout, scales and thresholds, and entities"></td>
  </tr>
</table>

## Requirements

- Home Assistant 2025.1 or newer (2026.6 or newer for the card-picker
  suggestion)
- The **Tempest** integration
  ([julianbow/TempestHomeAssistant](https://github.com/julianbow/TempestHomeAssistant)),
  available in the Home Assistant Marketplace
- Optional: the built-in **Moon** integration, for the moon phase panel

## Installation

### Home Assistant Marketplace (Recommended)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=trevnologies&repository=ha-tempest-lightmap-card&category=plugin)

1. Click the badge above. It opens your Home Assistant instance directly to
   this repository in the Marketplace (requires
   [My Home Assistant](https://www.home-assistant.io/integrations/my/),
   on by default for most setups)
2. Install **Tempest LightMap Card**, then hard-refresh your browser

Or manually:

1. **Settings → Marketplace → Add from link**
2. Repository: `https://github.com/trevnologies/ha-tempest-lightmap-card`, Type: **Dashboard**
3. Install **Tempest LightMap Card**, then hard-refresh your browser

The Marketplace registers the dashboard resource for you.

### Manual

1. Download `tempest-lightmap-card.js` from the [latest release](https://github.com/trevnologies/ha-tempest-lightmap-card/releases/latest)
2. Copy it to `/config/www/tempest-lightmap-card.js`
3. **Settings → Dashboards → ⋮ → Resources → Add resource**:
   URL `/local/tempest-lightmap-card.js?v=1.1.1`, type **JavaScript module**
4. Hard-refresh your browser. Change the `?v=` value after every update.

## Adding the card

- **Card picker:** in **By entity**, select your Tempest weather entity or
  any Tempest sensor and pick **Tempest LightMap Card** under *Community*
  (Home Assistant 2026.6+). Or find it in **By card**.
- **YAML:** the minimal configuration is just the type:

  ```yaml
  type: custom:tempest-lightmap-card
  ```

The card is designed for a **Panel** view. In a Sections view it takes the
full width.

## Chart tooltips

With a mouse, hover over any of the 24-hour charts or the daily rain chart
to see the time and value under the pointer. The 24-hour charts are drawn in
15-minute buckets (the average, or the highest gust), so the tooltip shows
that bucket's value.

## Tapping the card

Tapping a value opens the same entity dialog you get from the integration's
device page. The most specific part wins, so tapping the gust figure inside
the wind scale opens the gust sensor, and tapping elsewhere in that row opens
wind speed.

| Tap | Opens |
|-----|-------|
| Temperature, temperature chart, temperature bar | Air temperature |
| Condition icon or text, forecasts, conditions panel | Weather entity |
| "feels like", header stats, dew point text | That sensor |
| Live / stale indicator | Last update timestamp |
| Humidity and wind direction dials | Humidity / wind direction |
| Each scale | Its sensor (gust figure opens wind gust) |
| Pressure trend / pressure value | Pressure trend / sea-level pressure |
| Moon phase panel | Moon phase |
| Wind, pressure and daily rain charts | Wind speed, sea-level pressure, rain today (legend entries open their own sensor) |

Wind speed and wind direction update every few seconds, so many setups leave
them out of the recorder. For those two, taps and the 24-hour wind chart use a
recorded `<entity>_average` sensor when one exists (for example
`sensor.my_station_wind_speed_average`), while the card keeps showing the live
value. To choose the history entity yourself:

```yaml
history:
  wind: sensor.my_station_wind_speed_average
  dir: sensor.my_station_wind_direction_average
```

## Visual editor

Everything below can be set from the card editor; the YAML is shown for
reference. Anything left at its default is not written to the config.

### General

| Option | Description | Default |
|--------|-------------|---------|
| `title` | Text on the side tab | `Weather station` |
| `weather` | Tempest weather entity | Auto-detected |
| `direction_lean` | Colour of the second bar on the wind direction dial, lit when the wind is between two points (e.g. NNW lights N plus NW): `faded` (faded orange), `grey` (warm grey) or `amber` (dark amber) | `faded` |
| `time_zone` | Time zone for every time and date on the card, and for where days start (daily rain, *Today*, rain since midnight): `server` (Home Assistant's configured time zone), `local` (the viewing device's time zone) or an IANA zone such as `America/New_York`. An unknown zone falls back to `server` | `server` |

### Layout

Panels can be reordered and hidden. The items inside the **Header**,
**Scales** and **Conditions row** panels can be reordered and hidden within
their own panel; an item can't be moved to a different panel. A panel whose
items are all hidden is not shown.

| Panel id | Items |
|----------|-------|
| `header` | `dew_point`, `rain_today`, `lightning`, `sun` |
| `hourly_forecast` | |
| `daily_forecast` | |
| `humidity` | |
| `wind_direction` | |
| `scales` | `precipitation`, `uv`, `rain_today`, `wind` |
| `conditions` | `conditions`, `pressure`, `moon` |
| `temperature_chart` | |
| `wind_chart` | |
| `pressure_chart` | |
| `rain_chart` | |
| `temperature_bar` | |

```yaml
panels: [header, temperature_bar, hourly_forecast]   # listed first, in this order; the rest follow
items:
  conditions: [moon, pressure, conditions]
hide_panels: [humidity]
hide_items: [header.lightning, scales.uv]
```

Panels flow to fill gaps, so a narrow panel moved next to a wide one may sit
beside it rather than below it.

### Scales and thresholds

Leave any of these out to use the default for your units. Each field falls
back to its own default, so you can set just `min` or `max`.

- **Rain today** and **wind** pick their `bars` (2–13) from round numbers,
  with small gaps at the low end and larger ones toward the top:
  - rain 0.01–2 in, 10 bars → 0.01, 0.15, 0.30, 0.50, 0.80, 1.00, 1.25, 1.50, 1.75, 2.00
  - rain 0–0.5 in, 10 bars → 0.00, 0.04, 0.08, 0.10, 0.15, 0.20, 0.25, 0.30, 0.40, 0.50
  - wind 2–50 mph, 11 bars → 2, 4, 6, 8, 10, 15, 20, 25, 30, 40, 50

  A narrow range may yield fewer bars than requested.
- **Temperature bar** always steps by 10; `min` and `max` round to tens.

An invalid range (`max` not above `min`) falls back to the default.

| Option | Description | Default (imperial / metric) |
|--------|-------------|-----------------------------|
| `temperature_bar` | `min` and `max` of the bottom temperature bar, rounded to tens (the bar always steps by 10; the second row shows the ones digit) | 10–110 °F / −10–40 °C |
| `rain_scale` | `min`, `max` and number of `bars` of the *Rain today* scale (graduated) | 0.2–3.0 in / 5–75 mm, 10 bars (built-in uneven steps until you set a value) |
| `wind_scale` | `min`, `max` and number of `bars` of the *Wind and gust* scale, in the wind sensor's unit (graduated) | 2–50 mph / 5–80 km/h, 11 bars |
| `rain_intensity` | `moderate` and `heavy` thresholds, per hour | 0.1 / 0.3 in, 2.5 / 7.6 mm |
| `alerts` | `heat` (heat index) and `wind` (wind speed) that light the heat and wind icons | 95 °F / 35 °C, 20 mph (converted to your wind unit) |

```yaml
temperature_bar: { min: 20, max: 110 }             # 10 marks
rain_scale: { min: 0, max: 0.5 }                   # dry climates: 0.00, 0.04, 0.08, 0.10 … 0.50
wind_scale: { max: 30, bars: 8 }                   # 2, 4, 8, 10, 15, 20, 25, 30
alerts: { heat: 105 }
```

### Entities

Every entity is found automatically from the Tempest device. In the editor,
**Customize entities** is off by default, which keeps everything automatic.
Turning it on lists every entity, pre-filled with the one detected now, each
with a **Show** toggle and a picker. Turning it off again removes all entity
overrides and exclusions from the config.

- **Show off** (`exclude`) hides every part of the card that uses that
  entity. For example, excluding `strikes` removes the lightning header stat
  (the lightning icon then follows only the weather condition); excluding
  `moon` removes the moon phase panel.
- **Picker** (`entities`) overrides the auto-detected entity.

| Key | Used for |
|-----|----------|
| `temp` | Air temperature, 24h chart, temperature bar |
| `feels` | Feels-like temperature |
| `dew` | Dew point |
| `hum` | Humidity dial |
| `wind` / `gust` | Wind scale and 24h chart |
| `dir` | Wind direction dial |
| `press` | Sea-level pressure and 24h chart |
| `trend` | Pressure trend (`falling` / `steady` / `rising`) |
| `uv` | UV index |
| `rate` | Precipitation intensity, "raining now" |
| `rain` | Rain today, 30-day chart, days since rain |
| `rain_yesterday` | Final total for yesterday (after Tempest's Rain Check correction); used for past days in the 30-day chart, so they match the Tempest app. Optional: without it, past days use `rain` |
| `strikes` | Lightning strikes, last 3h |
| `heat` | Heat index (heat alert) |
| `ts` | Live / stale indicator |
| `moon` | Moon phase (Moon integration) |
| `sun` | Sunrise / sunset |

```yaml
exclude: [strikes, heat]
entities:
  temp: sensor.my_station_air_temperature
```

The card works out "raining now", days since rain and the 24-hour pressure
range itself. If you prefer your own helpers, set them in YAML:
`entities: { raining: …, since: …, pmin: …, pmax: … }`.

## Known limitations

- Entities are discovered from the Tempest integration listed under
  Requirements; other weather integrations need every entity set by hand.
- The *Next 12 hours* and *10-day* panels need a weather entity that provides
  hourly and daily forecasts.

## License

[Apache-2.0](LICENSE)

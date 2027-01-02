# Changelog

## 1.4.2

### Changed
- The "now" column in *Next 12 hours* shows whether it is raining instead of leaving the rain row empty: a full bar labelled **raining** while it rains, or a short bar labelled **dry**. Tempest has no rain chance for the current hour. It uses the card's raining or precipitation intensity sensor when set (as elsewhere on the card), otherwise the weather condition.

## 1.4.1

### Fixed
- *Next 12 hours* labelled the first forecast hour "now", but Tempest's hourly forecast starts at the next whole hour, so at 5:37 pm the 6 pm forecast showed as "now" and the chart seemed to skip 6 pm. The first column is now a live reading (the station's current temperature and condition, with no rain-chance bar), followed by the next 11 forecast hours.

## 1.4.0

### Added
- `time_zone` option: `server` (default), `local`, or an IANA zone such as `America/New_York`. In the visual editor it is a searchable list of every time zone, alphabetical, with its current UTC offset.

### Changed
- Times and dates now use Home Assistant's time zone by default, not the viewing device's. This covers sunrise/sunset, chart axes and tooltips, the forecast labels and *Today*. Days in *Daily rain · 30 days*, rain since midnight and *days since rain* also start at midnight in that zone, so a phone or browser in another time zone shows the same values as the server. Set `time_zone: local` to keep the old behaviour.

### Fixed
- Labels and tooltip dates on the 30-day rain chart could show the wrong day around a daylight-saving change.

## 1.3.3

### Changed
- *Daily rain · 30 days* uses Tempest's final daily totals for past days. Tempest corrects each day's rain after midnight (Rain Check), and the *Rain Accumulation (Yesterday)* sensor carries that corrected value, while *Rain Accumulation (Today)* is the raw running total. Past days now come from the yesterday sensor's statistics, and yesterday's bar from its live value once it rolls over, so they match the Tempest app. Today still uses the live running total. *Days since rain* follows the same totals.

### Added
- `rain_yesterday` entity (auto-detected from the Tempest integration, or set under `entities:`). Without it, past days use the rain-today sensor as before.

## 1.3.2

### Fixed
- *Daily rain · 30 days*: a day after a rainy day showed at least the previous day's total, because the daily maximum of a rain-today sensor includes the last value before its midnight reset. Daily totals now come from hourly statistics, skipping the hour in which the sensor resets, and today's bar uses the sensor's live value. The chart total and *days since rain* are corrected with it.

## 1.3.1

### Changed
- *Wind and gust* scale: gust is now red, matching the *Wind and gust · 24h* chart (it was light yellow, hard to tell from wind).
- Wind direction dial: the second bar, lit when the wind is between two points, is now faded orange instead of light yellow, so the main direction stands out.

### Added
- `direction_lean` option (also in the visual editor) to pick that second bar's colour: `faded` (default), `grey` or `amber`.

## 1.3.0

### Added
- History for fast-updating wind sensors: tapping wind speed or wind direction, and the wind line in *Wind and gust · 24h*, use a recorded `<entity>_average` sensor when one exists, so they still show history when the live sensors are left out of the recorder. The card keeps showing the live values. A new `history:` option (`wind`, `dir`) sets the history entity explicitly.
- Hover tooltips on the four charts: with a mouse, hovering shows a guide line and the time and value of each line (15-minute buckets) or the date and total of a rain bar. Tapping still opens the entity dialog.

### Fixed
- The wind line in *Wind and gust · 24h* drew flat when the live wind sensor was excluded from the recorder; it now uses the recorded average sensor (see above).

## 1.2.1

### Fixed
- In the iOS companion app, the Weather view still jumped while scrolling, now to the wind or humidity panels when they updated. Changed panels are now updated in place (only the values that changed are written) instead of being rebuilt, and nothing inside the card can be used as a scroll anchor (`overflow-anchor: none`).

## 1.2.0

### Changed
- *Next 12 hours* on a phone: when the card is 520 px wide or narrower, the chart shows about six hours at a time at a readable size. Swipe left or right for the rest; it snaps to the first or second half, and two dots show which half is in view. Wider cards are unchanged.
- The swipe position is kept when the card refreshes, so it doesn't jump back to the start as new readings arrive.

### Fixed
- In the iOS companion app, scrolling down the Weather view jumped back to the top every time a sensor updated. The card used to rebuild itself completely on every update; it now replaces only the panels whose content changed and leaves the rest untouched.

## 1.1.1

### Fixed
- Conditions row: it now stays on one line only while every label fits, and stacks as soon as it doesn't. Before, between about 900 and 1000 px wide the icons and labels were crammed together. The width it needs depends on which groups are shown; with all three it's about 1000 px.
- Conditions row when stacked: each heading puts its title on the left and its value on the right, like the other panels.
- Visual editor: the *Number of bars* hints for the rain-today and wind scales now show the marks the defaults for your units actually produce.

### Documentation
- Screenshots of the card on desktop and on a phone, and of the visual editor, in the README.

## 1.1.0

### Added
- Works with no configuration: finds the Tempest weather entity and every sensor on its device.
- Visual editor: title, weather entity, layout, scales and thresholds, and a Customize entities toggle.
- Layout: reorder or hide any panel, and reorder or hide the items inside the Header, Scales and Conditions row panels.
- Adjustable temperature bar range, graduated rain-today and wind scales (min, max, number of bars), rain-intensity thresholds, and heat/windy alert thresholds.
- Tap any value to open Home Assistant's entity dialog for it.
- Card picker suggestion for Tempest weather entities and sensors (Home Assistant 2026.6+).
- Full-width sizing in Sections views.

### Changed
- Temperature, wind and pressure are shown in each sensor's unit; rain follows the Home Assistant unit system. Metric installs no longer show imperial values.
- "Raining now", days since rain and the 24-hour pressure range are worked out by the card. Separate helper entities are no longer needed (they can still be set under `entities:`).
- The moon phase panel is optional and hidden when the Moon integration isn't installed.
- Titles and entity text are escaped before rendering.

### Upgrading
- Existing configs keep working; any `entities:` overrides are still honoured.

## 1.0.5

### Changed
- Default header title is now "Weather station". Set `title:` in the card config to use your own.

### Added
- Initial repository import of the card (previously distributed as a single file).

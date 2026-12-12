# Fridge Card

A Lovelace custom card for Home Assistant that shows freezer and fridge temperatures in a clean, minimal fridge illustration.

## Preview

![Fridge Card preview](assets/image.png)

## Features

- Simple Home Assistant-style visual
- Multiple fridge layouts: `default`, `inverted`, `dual_door`, `side_by_side`, `freezer`
- Visual editor support in Lovelace
- Works with one or two sensors: `freezer_entity` and/or `fridge_entity`
- Custom section labels (`freezer_label`, `fridge_label`), e.g. in your language
- Clickable temperature readings that open the Home Assistant entity history/more-info dialog
- Graceful fallback for missing, `unknown`, and `unavailable` entities
- Installable from the Home Assistant Marketplace (or HACS on 2026.10 and older) as a custom `Dashboard` repository

## Installation

### Marketplace (recommended)

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=chiconws&repository=ha-fridge-card&category=plugin)

1. Click the button above. If Home Assistant asks, confirm adding the repository.
2. Download **Fridge Card** in **Settings → Marketplace**.
3. Reload the browser if requested.

On Home Assistant 2026.10 or older, use HACS instead:
[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=chiconws&repository=ha-fridge-card&category=plugin)
Then download **Fridge Card** in HACS and reload the browser if requested.

If the resource is not added automatically, add it manually:

```yaml
lovelace:
  resources:
    - url: /local/community/ha-fridge-card/ha-fridge-card.js?v=1
      type: module
```

Then restart Home Assistant and reload the browser. After each update, change the `v` value (for example to the new version) so browsers load the new file.

### Manual

1. Copy `dist/ha-fridge-card.js` to:
   `/config/www/community/ha-fridge-card/ha-fridge-card.js`
2. Add the resource:

```yaml
lovelace:
  resources:
    - url: /local/community/ha-fridge-card/ha-fridge-card.js?v=1
      type: module
```

Then restart Home Assistant and reload the browser. After each update, change the `v` value (for example to the new version) so browsers load the new file.

## Usage

```yaml
type: custom:ha-fridge-card
title: Fridge
layout: default
freezer_entity: sensor.freezer_temperature
fridge_entity: sensor.fridge_temperature
```

Side-by-side example (freezer left, fridge right):

```yaml
type: custom:ha-fridge-card
title: Fridge
layout: side_by_side
freezer_entity: sensor.freezer_temperature
fridge_entity: sensor.fridge_temperature
```

![Side-by-side layout preview](assets/side-by-side-preview.png)

## Options

| Name | Required | Description |
| --- | --- | --- |
| `freezer_entity` | No* | Entity ID for the freezer temperature sensor |
| `fridge_entity` | No* | Entity ID for the fridge temperature sensor |
| `title` | No | Card title. Default: `Fridge` |
| `show_title` | No | Set to `false` to hide the title. Default: `true` |
| `show_dispenser` | No | Set to `true` to draw an ice dispenser on the fridge door (all layouts except `freezer`). Default: `false` |
| `layout` | No | Fridge illustration layout. Options: `default`, `inverted`, `dual_door`, `side_by_side`, `freezer` |
| `freezer_label` | No | Label above the freezer temperature. Default: `Freezer` |
| `fridge_label` | No | Label above the fridge temperature. Default: `Fridge` |

\* Configure at least one of `freezer_entity` or `fridge_entity`. When `layout: freezer`, `freezer_entity` is required.

## Notes

- The card reads `unit_of_measurement` from each entity.
- If a unit is missing, it falls back to `°C`.
- If an entity is missing or unavailable, the card shows `--`.
- If only one entity is configured, the card hides the other temperature zone automatically.

## Removal

1. Remove the card from your dashboards.
2. Remove **Fridge Card** in **Settings → Marketplace** (or HACS), or delete
   `/config/www/community/ha-fridge-card/` if you installed it manually. Delete the
   dashboard resource too if you added it by hand.
3. Reload the browser.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, build and releases.

## HACS Validation

This repository includes a HACS validation workflow in [.github/workflows/hacs.yaml](.github/workflows/hacs.yaml).

## Releases

For Marketplace and HACS distribution, publish GitHub Releases with an updated `dist/ha-fridge-card.js`.

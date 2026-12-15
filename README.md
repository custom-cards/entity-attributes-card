# Entity attributes

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=custom-cards&repository=entity-attributes-card&category=plugin)

<!-- ha-marketplace:exclude-start -->

## Installation

Since Home Assistant 2026.11, HACS ships with Home Assistant as the **Marketplace** (Settings > Marketplace). It installs the card and registers the dashboard resource for you.

1. Open **Settings** > **Marketplace** (or HACS on an older version).
2. Search for **entity-attributes-card** and select it.
3. Select **Download**, then reload your browser.

### Manual

1. Download `entity-attributes-card.js` from the latest release.
2. Copy it to `<config>/www/entity-attributes-card.js`.
3. Add a resource entry in your dashboard settings:

```yaml
resources:
  - url: /local/entity-attributes-card.js
    type: module
```

<!-- ha-marketplace:exclude-end -->

Entity attributes allows you to show basic attributes from multiple entities.

![enitty-attributes-card](https://user-images.githubusercontent.com/7738048/42527876-8e9f1206-8482-11e8-9e19-b5ffbfbf8474.png)

**Options**

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| type | string | **Required** | `custom:entity-attributes-card`
| title | string | optional | A title for the card
| heading_name | string | 'Attributes' | Heading of the attribute column
| heading_state | string | 'States' | Heading of the states column
| filter | object | **Required** | A filter object that can contain `include` and `exclude` sections

⚠️ `include` and `exclude` can be simple lists (format `[domain]`.`[entity]`.`[attribute]`) or objects of type below. `[attribute]` can also be a pattern.

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| key | string | **Required** | A pattern for the attribute. Example: `media_player.bedroom.media_title`
| name | string | optional | A string to replace the actual attribute name with
| unit | string | optional | A string to append an arbitrary unit to the value

**Example**

```yaml
- type: custom:entity-attributes-card
  title: Attributes Card
  heading_name: List
  heading_state: States
  filter:
    include:
      - key: climate.hvac.*
      - key: media_player.bedroom.app_name
        name: Application
      - key: media_player.bedroom.media_title
        name: Media center
      - climate.heatpump.current_temperature
      - vacuum.xiaomi_mi_robot.battery_level
        unit: %
```

How to embed this inside `entities` card:

![screen shot 2018-07-09 at 13 47 38](https://user-images.githubusercontent.com/7738048/42446481-1ac27c1e-837f-11e8-94e7-02ef35f2d853.png)

```yaml
- type: entities
  title: Entities card
  entities:
    - media_player.bedroom
    - type: custom:entity-attributes-card
      entity: media_player.bedroom
      filter:
        include:
          - media_player.bedroom.app_name
          - media_player.bedroom.media_title
    - sensor.short_name
    - sensor.battery_sensor
```

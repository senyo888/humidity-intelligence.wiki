![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# UI Gallery

The UI Gallery is the browseable visual index for reusable Humidity Intelligence
dashboard examples.

Use it to compare mobile, tablet, wall-panel, and legacy-compatible card layouts before
choosing which generated dashboard style to export or adapt.

## Source Of Truth

The repository remains the canonical source for dashboard YAML, preview assets,
contribution rules, generated-card compatibility, and review history:

- [Gallery source](https://github.com/senyo888/humidity-intelligence/tree/main/ui-gallery)
- [Generated card templates](https://github.com/senyo888/humidity-intelligence/tree/main/custom_components/humidity_intelligence/ui/cards)
- [Contributing UI Gallery examples](https://github.com/senyo888/humidity-intelligence/blob/main/ui-gallery/CONTRIBUTING.md)

This Wiki page is a visual navigation layer. It must not define new entity semantics,
backend behavior, lane priority, generated-card logic, diagnostics, migration
requirements, or release state.

For a real Home Assistant install, prefer cards exported by
`humidity_intelligence.dump_cards` so placeholders match your generated entities.

See the [UI guide](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/ui/README.md)
for current card behavior and the
[canonical gallery](https://github.com/senyo888/humidity-intelligence/tree/main/ui-gallery)
for the matching YAML.

## The v2.2 dashboard

| Mobile · Everyday monitoring | Tablet · Window and equipment advice |
| --- | --- |
| <a href="assets/ui-v2.2/mobile-dashboard.jpg"><img src="assets/ui-v2.2/mobile-dashboard.jpg" width="350" alt="Mobile HI dashboard with blue guidance and Stability Score."></a> | <a href="assets/ui-v2.2/tablet-dashboard.png"><img src="assets/ui-v2.2/tablet-dashboard.png" width="300" alt="Tablet HI dashboard showing a window closing suggestion and an air-quality response."></a> |

The centred logo gives you window advice. The reason below the status chip explains the equipment response. [See the dashboard during a humidity alert](assets/ui-v2.2/alert-dashboard.jpg).

## HI Ventilation Guidance

![Standalone HI Ventilation Guidance card](assets/ui-v2.2/standalone.png)

Use the standalone logo for the indoor target graph and its body for the full comparison. The V2 Mobile and Tablet logos open the full panel directly. [Ventilation Guidance](Ventilation-Guidance) · [Version-specific export and replacement](Generated-Dashboards)

## Default V2 Mobile AQ

[Historical v2.1 air-quality example](assets/archive/ui-v2.1/air-quality-response.png)

- Example: V2 Mobile YAML, optimised for phones and narrow dashboard panels
- Shown here: air-quality response
- [Current template](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/ui/cards/v2_mobile.yaml)
- [Canonical example notes and YAML](https://github.com/senyo888/humidity-intelligence/tree/main/ui-gallery/default-v2-mobile-aq)
- Required custom cards: `card-mod`, `button-card`, `mod-card`, `apexcharts-card`

## Default V2 Tablet Zone 1 Cooking

- Example: V2 Tablet YAML for tablets, wall panels and wider dashboard views
- [Current template](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/ui/cards/v2_tablet.yaml)
- [Canonical example notes and YAML](https://github.com/senyo888/humidity-intelligence/tree/main/ui-gallery/default-v2-tablet-zone-1-cooking)
- Required custom cards: `card-mod`, `button-card`, `mod-card`, `apexcharts-card`

<details>
<summary>Historical dashboard examples</summary>

## Everyday monitoring and humidification

Normal monitoring keeps the readings and reason visible even when no ventilation
response is selected. Humidifier demand is independent of the ventilation lane.

<img src="assets/archive/ui-v2.1/normal-monitoring.png" width="320" alt="Normal monitoring with environmental readings and Stability score">
<img src="assets/archive/ui-v2.1/humidification-active.png" width="320" alt="Humidification active while ventilation remains in Normal">

## Output monitoring

The output summary shows what Home Assistant reports and highlights configured
monitoring conditions. Missing monitoring remains visible; an On state alone does
not prove the device is physically doing its job.

<img src="assets/archive/ui-v2.1/output-monitoring-summary.png" width="320" alt="Output monitoring summary showing active outputs and reported conditions">

For alerts and operating gates, see [Understanding Control Decisions](Understanding-Control-Decisions).
For collection progress, deductions and history, see [Stability Score](Stability-Score).

### Earlier layout previews

- [v2.0.10-beta.7 Mobile AQ layout](assets/ui-gallery/default-v2-mobile-aq.png)
- [v2.0.10-beta.7 Tablet cooking layout](assets/ui-gallery/default-v2-tablet-zone-1-cooking.jpg)

</details>

## Default V1 Mobile

![Default V1 Mobile](assets/ui-gallery/default-v1-mobile.png)

- Style: legacy-compatible mobile layout with comfort band and humidity constellation
- Optimised for: phones and users keeping a V1-style dashboard presentation
- Source template: [`custom_components/humidity_intelligence/ui/cards/v1_mobile.yaml`](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/ui/cards/v1_mobile.yaml)
- Required custom cards: `card-mod`, `button-card`, `mod-card`, `apexcharts-card`
- Canonical files: [example notes](https://github.com/senyo888/humidity-intelligence/tree/main/ui-gallery/default-v1-mobile), [card YAML](https://github.com/senyo888/humidity-intelligence/blob/main/ui-gallery/default-v1-mobile/card.yaml)

## Submitting Gallery Examples

Submit new examples through repository pull requests, not direct Wiki edits.

Every accepted example should include:

- `ui-gallery/<card-id>/README.md`
- `ui-gallery/<card-id>/card.yaml` or `dashboard.yaml`
- `ui-gallery/<card-id>/preview.png`

Gallery examples must preserve backend truth, use canonical HI entities or sanitized
placeholders, document required frontend cards, and exclude private entity IDs,
addresses, device IDs, tokens, internal URLs, and personal data.

---

| Previous | Next |
| :-- | --: |
| [Generated Dashboards](Generated-Dashboards) | [Services Reference](Services-Reference) |

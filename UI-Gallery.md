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

The current preview images predate v2.0.10-beta.7 and are layout references only.
They do not prove the candidate's single Current Air Control chip row, cyan `On` and
`Requested` chips, or final reason wording. Fresh candidate previews require
separately authorized live install, restart, card replacement, and mobile/tablet
playback before this Wiki can be updated honestly.

That image-evidence boundary protects the accuracy of this Wiki only. Missing,
blocked, incomplete, or failed HA Lab playback is advisory and does not block HI
promotion, tagging, publication, or Stable approval.

## Default V2 Mobile AQ

![Default V2 Mobile AQ](assets/ui-gallery/default-v2-mobile-aq.png)

- Style: mobile-first V2 control surface with air-quality lane active state
- Optimised for: phones and narrow dashboard panels
- Source template: [`custom_components/humidity_intelligence/ui/cards/v2_mobile.yaml`](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/ui/cards/v2_mobile.yaml)
- Required custom cards: `card-mod`, `button-card`, `mod-card`, `apexcharts-card`
- Canonical files: [example notes](https://github.com/senyo888/humidity-intelligence/tree/main/ui-gallery/default-v2-mobile-aq), [card YAML](https://github.com/senyo888/humidity-intelligence/blob/main/ui-gallery/default-v2-mobile-aq/card.yaml)

## Default V2 Tablet Zone 2

![Default V2 Tablet Zone 2](assets/ui-gallery/default-v2-tablet-zone-2.png)

- Style: tablet-friendly V2 control surface with Zone 2 active state
- Optimised for: tablets, wall panels, and wider dashboard views
- Source template: [`custom_components/humidity_intelligence/ui/cards/v2_tablet.yaml`](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/ui/cards/v2_tablet.yaml)
- Required custom cards: `card-mod`, `button-card`, `mod-card`, `apexcharts-card`
- Canonical files: [example notes](https://github.com/senyo888/humidity-intelligence/tree/main/ui-gallery/default-v2-tablet-zone-2), [card YAML](https://github.com/senyo888/humidity-intelligence/blob/main/ui-gallery/default-v2-tablet-zone-2/card.yaml)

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

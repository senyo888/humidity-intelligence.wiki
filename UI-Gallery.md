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

The V2 dashboard previews below are exact live `2.0.10-beta.7` captures. Home
Assistant was restarted, the beta.7 cards were freshly exported with `dump_cards` or
`view_cards`, the complete Manual-card YAML was replaced, and the
dashboard/browser cache was refreshed before capture.

They are package-and-card UI evidence only. They do not prove soak completion,
Stable approval, release approval, or HACS publication. The two before/after images
are editorial comparisons built from refreshed beta.7 UI evidence, not continuous
playback records.

## Default V2 Mobile AQ

![Default V2 Mobile AQ](assets/ui-gallery/default-v2-mobile-aq.png)

- Style: mobile-first V2 control surface with air-quality lane active state
- Optimised for: phones and narrow dashboard panels
- Source template: [`custom_components/humidity_intelligence/ui/cards/v2_mobile.yaml`](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/ui/cards/v2_mobile.yaml)
- Required custom cards: `card-mod`, `button-card`, `mod-card`, `apexcharts-card`
- Canonical files: [example notes](https://github.com/senyo888/humidity-intelligence/tree/main/ui-gallery/default-v2-mobile-aq), [card YAML](https://github.com/senyo888/humidity-intelligence/blob/main/ui-gallery/default-v2-mobile-aq/card.yaml)

## Default V2 Tablet Zone 1 Cooking

![Default V2 Tablet Zone 1 Cooking](assets/ui-gallery/default-v2-tablet-zone-1-cooking.jpg)

- Style: tablet-friendly V2 control surface with the Zone 1 cooking lane selected
- Optimised for: tablets, wall panels, and wider dashboard views
- Source template: [`custom_components/humidity_intelligence/ui/cards/v2_tablet.yaml`](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/ui/cards/v2_tablet.yaml)
- Required custom cards: `card-mod`, `button-card`, `mod-card`, `apexcharts-card`
- Canonical files: [example notes](https://github.com/senyo888/humidity-intelligence/tree/main/ui-gallery/default-v2-tablet-zone-1-cooking), [card YAML](https://github.com/senyo888/humidity-intelligence/blob/main/ui-gallery/default-v2-tablet-zone-1-cooking/card.yaml)

## The simple reason

The alert logic and deterministic lane order are unchanged. These editorial
comparisons show how beta.7 connects the same backend facts into explanations that
are easier to scan.

![Alert reason before and after](assets/ui-gallery/comparison-alert-reason-before-after.png)

*The same alert decision: what triggered it, which zone responds, and why HI selected it.*

![Reason field before and after](assets/ui-gallery/comparison-reason-field-before-after.png)

*What happened, why it happened, and what HI is doing.*

## More 2.0.10-beta.7 states

| State | Public preview |
| --- | --- |
| Manual override — HI steps back and says so | <img src="assets/ui-gallery/mobile-manual-override-active.jpg" width="260" alt="Live beta.7 Manual override state"> |
| Disabled — automatic control is intentionally off | <img src="assets/ui-gallery/mobile-automatic-control-disabled.jpg" width="260" alt="Live beta.7 automatic control disabled state"> |
| Output fault — uncertainty remains visible | <img src="assets/ui-gallery/tablet-aq-humidifier-fault.jpg" width="260" alt="Live beta.7 AQ response with a humidifier output fault"> |
| Bathroom response — room, zone, and observed output together | <img src="assets/ui-gallery/mobile-zone2-bathroom-output-on.jpg" width="260" alt="Live beta.7 Zone 2 bathroom response with observed output on"> |
| High-humidity alert — danger, source, zone, and response stay explicit | <img src="assets/ui-gallery/mobile-high-humidity-alert.jpg" width="260" alt="Live beta.7 high-humidity alert response"> |
| Monitoring honestly when an output is unknown | <img src="assets/ui-gallery/mobile-monitoring-output-unknown.jpg" width="260" alt="Live beta.7 monitoring state with an unknown humidifier output"> |

The Monitoring/Unknown source is lower resolution, so it is supporting state evidence
rather than a primary README or site image.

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

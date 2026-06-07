# Air Quality and CO Safety

Humidity Intelligence can work with configured air-quality telemetry, but it is not a
health, compliance, or certified life-safety system.

This page explains the public support boundary in plain language.

## What AQ Means In HI

Air quality support is telemetry-driven. HI reflects the Home Assistant entities you
configure and uses the current release's deterministic logic to decide whether an AQ
response is eligible.

Depending on your setup and release, AQ telemetry can include:

- indoor air quality, often shown as IAQ
- PM2.5 fine particulate matter
- VOC volatile organic compounds
- CO2 carbon dioxide
- CO carbon monoxide

HI should not invent AQ thresholds, health categories, alert levels, or dashboard-only
meaning that the backend does not produce.

## Where AQ Sits In Priority

Normal AQ response sits below emergency and moisture-risk lanes.

That means AQ can be deferred by:

- carbon-monoxide emergency
- humidity danger
- mould danger or risk
- condensation danger or risk
- zone demand
- global gates

If the dashboard shows AQ telemetry but HI is not selecting the AQ lane, check the
active reason and lane priority before assuming AQ is broken.

## IAQ

Indoor air quality values come from the user's configured Home Assistant sensors.

Different vendors use different IAQ scales. HI can display and aggregate configured
numeric IAQ values, but it does not certify what a vendor-specific IAQ score medically
means.

If all configured IAQ inputs are unknown, unavailable, or non-numeric, HI should not
invent an average.

## PM2.5

PM2.5 means fine particulate matter. Common indoor sources include cooking, smoke,
candles, dust disturbance, vacuuming, fireplaces, outdoor pollution entering the home,
or wildfire/smog ingress.

HI can surface configured PM2.5 telemetry and, where suitable outputs are configured,
use available devices to support a response. It does not promise medical outcomes or
guaranteed particle removal.

## VOC

Volatile organic compounds can come from cleaning products, aerosols, paints, solvents,
adhesives, new furniture, scented products, stored fuels, and similar household
sources.

HI can surface configured VOC telemetry and help correlate VOC changes with the home's
environmental state. It does not diagnose health risk or certify air safety.

## CO2

Carbon dioxide can be useful as an occupancy, ventilation, or stale-air signal when a
reliable sensor is configured.

CO2 is not the same as carbon monoxide. Treat them as separate telemetry types with
different safety meanings.

## Carbon Monoxide Safety

Carbon monoxide is dangerous.

HI can reflect configured carbon-monoxide telemetry and can use configured CO readings
in its emergency behavior where supported by the current release. It does not create
certified detection hardware.

Do not rely on Humidity Intelligence as your only carbon-monoxide detection or alerting
system.

Use certified carbon-monoxide alarms installed and maintained according to local
regulations, manufacturer guidance, and building or fire-safety requirements. If a CO
alarm sounds or CO exposure is suspected, follow local emergency guidance.

## Support Checklist

For AQ or CO support issues, include:

- HI version
- Home Assistant version
- affected AQ type
- configured source sensor type
- whether the source entity is numeric, unknown, unavailable, or non-numeric
- active HI lane and reason text
- native Home Assistant diagnostics
- sanitized screenshots only if useful

Do not post private entity IDs, addresses, internal URLs, device IDs, tokens, or
personal telemetry publicly.

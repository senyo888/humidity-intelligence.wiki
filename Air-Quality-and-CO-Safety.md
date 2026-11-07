![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Air Quality and CO Safety

Humidity Intelligence can work with configured air-quality telemetry as a Home
Assistant awareness and response layer. Certified health, compliance, and life-safety
responsibilities stay with the appropriate dedicated devices and official guidance.

This page explains the public support boundary in plain language.

## V2.1.2 unit and clearance changes

V2.1.2 preparation normalizes VOC concentration to ppb, CO/CO₂ to ppm and PM2.5
to µg/m³. Unsupported or invalid readings remain visible as incomplete evidence.
VOC indices and mass concentrations cannot be inferred as ppb. Check source units
and existing thresholds before updating; HI does not rewrite sensors, thresholds
or history. See the [canonical unit table and migration guide](https://github.com/senyo888/humidity-intelligence/blob/main/docs/home-assistant-2026.11.md#air-quality-units-and-co-clearance).

An active CO emergency clears only after every configured source provides valid
readings below the clear threshold for a fresh, continuous two-minute hold.
Missing or invalid evidence resets that hold. Highest-priority CO protection,
thresholds and lane order remain unchanged. See [v2.1.2 guidance](V2.1.2).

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

AQ thresholds, health categories, alert levels, and dashboard wording stay grounded in
configured entities and backend output from the current release.

## Where AQ Sits In Priority

Normal AQ response sits below emergency and moisture-risk lanes.

That means AQ can be deferred by:

- carbon-monoxide emergency
- humidity danger
- mould danger or risk
- condensation danger or risk
- zone demand
- global gates

When the dashboard shows AQ telemetry and another lane is active, the active reason and
lane priority usually explain why AQ is waiting.

## IAQ

Indoor air quality values come from the user's configured Home Assistant sensors.

Different vendors use different IAQ scales. HI can display and aggregate configured
numeric IAQ values, while the sensor vendor remains the authority for that scale's
meaning.

When all configured IAQ inputs are unknown, unavailable, or non-numeric, HI can keep
the aggregate honest by leaving it unavailable until numeric input returns.

## PM2.5

PM2.5 means fine particulate matter. Common indoor sources include cooking, smoke,
candles, dust disturbance, vacuuming, fireplaces, outdoor pollution entering the home,
or wildfire/smog ingress.

HI can surface configured PM2.5 telemetry and, where suitable outputs are configured,
use available devices to support a response. Medical outcomes and guaranteed particle
removal belong to certified equipment, environmental conditions, and professional
guidance.

## VOC

Volatile organic compounds can come from cleaning products, aerosols, paints, solvents,
adhesives, new furniture, scented products, stored fuels, and similar household
sources.

HI can surface configured VOC telemetry and help correlate VOC changes with the home's
environmental state. Health-risk diagnosis and air-safety certification stay with
appropriate sensors, standards, and professional guidance.

## CO2

Carbon dioxide can be useful as an occupancy, ventilation, or stale-air signal when a
reliable sensor is configured.

CO2 and carbon monoxide are separate telemetry types with different safety meanings.
Treating them separately keeps the reason panel clearer.

<a id="aq-evidence-in-the-v21-stability-score"></a>

## AQ evidence in the v2.1.1 Stability score

V2.1.1 uses schema 3/formula 4 and observes enabled individual CO2, PM2.5 and VOC
conditions per level, using configured IAQ only when that level has no individual
conditions enabled. Missing selected inputs remain incomplete evidence. Routine
non-CO AQ adds a recoverable additional deduction of up to 12 points; six observed-clear hours
remove it and missing evidence pauses recovery. CO and danger protections retain
their separate ceilings. These scoring rules do not change the engine's configured
AQ triggers, lane priority or output commands. Current backend CO emergency caps
the score at 0; current condensation/mould Danger or CO warning caps it at 54.
A high score is not proof of safe current air. See [Stability Score](Stability-Score)
and the canonical contract for exact deductions, evidence rules and ceilings.

## Carbon Monoxide Safety

> [!WARNING]
> Carbon-monoxide safety deserves primary, certified protection.
>
> HI can reflect configured carbon-monoxide telemetry and can use configured CO
> readings in its emergency behavior where supported by the current release.
> Certified CO alarms remain the primary detection hardware.
>
> Use certified carbon-monoxide alarms as the primary carbon-monoxide detection and
> alerting system. Install and maintain them according to local regulations,
> manufacturer guidance, and building or fire-safety requirements. If a CO alarm
> sounds or CO exposure is suspected, follow local emergency guidance.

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

Keep private entity IDs, addresses, internal URLs, device IDs, tokens, and personal
telemetry out of public issue text.

---

| Previous | Next |
| :-- | --: |
| [Why Environmental Stability Matters](Why-Environmental-Stability-Matters) | [Troubleshooting Generated UI](Troubleshooting-Generated-UI) |

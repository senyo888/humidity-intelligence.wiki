![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Humidity Intelligence Manual

Welcome to the Humidity Intelligence support manual.

Humidity Intelligence is a deterministic environmental control engine for Home
Assistant. The README is still the best place to start if you are installing the
integration or checking the current release. This Wiki is for the longer, practical
guides that help once you are using it in a real Home Assistant home.

Current Stable is **[v2.1.1](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.1)**,
dated 24 October 2026. Humidity Intelligence is included in the HACS default
integration repository. Check the version offered by HACS and the version actually
loaded in Home Assistant after a full restart; those are separate observations.

The README introduces HI and the current release. This Wiki contains the longer
configuration, migration, service and troubleshooting guides.

## v2.1.1 — Single-level dashboards and clearer update status

![Humidity Intelligence v2.1.1 release header](https://raw.githubusercontent.com/senyo888/humidity-intelligence/main/assets/release_banner/v2.1.1_release.png)

Single-level homes no longer need a dummy second level. Dashboard telemetry follows
saved Options, configured unavailable inputs remain visible, and optional HACS update
information stays separate from the UI revision status. Outputs text, calculated
temperature trends and self-check reports are also corrected. Minute-based trend
sampling can affect slope-dependent decisions; control priorities remain unchanged.

See [v2.1.1 upgrade guidance](V2.1.1) for the full changes and rollback steps.
Install the complete package and restart Home Assistant. From v2.1.0 or older card
revisions, refresh, export and replace the complete saved Manual-card YAML. Existing
beta.4 and RC.1 revision-13 cards remain compatible. No configuration or entity
migration is required; restarting clears in-memory Stability history.

For the latest available version, check [GitHub Releases](https://github.com/senyo888/humidity-intelligence/releases/latest)
and HACS. See [HACS and Updates](HACS-and-Updates) to verify the loaded identity.

<a id="v210--stability-score"></a>

## Previous release: v2.1.0 — Stability Score

The [v2.1.0 release](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.0)
was published on 12 October 2026 at 17:28 UTC. Its immutable
[source tag](https://github.com/senyo888/humidity-intelligence/tree/v2.1.0) identifies
reviewed commit `6da820967173d3d29910c909a3a2a688965aa3ac`. HACS visibility can lag
behind publication; check the version offered before updating.


![Humidity Intelligence v2.1 Stability Score release header](https://raw.githubusercontent.com/senyo888/humidity-intelligence/main/assets/release_banner/v2.1_release.png)

[Stability Score](Stability-Score) adds a longer view of environmental conditions:
a backend score, its supporting evidence, recent movement and recorded history.
Optional [output monitoring](Output-Monitoring) brings reported device conditions and
gaps in monitoring into the dashboard. Control still follows HI's defined priorities.
The built-in autumn target band is 50–60%, with humidity danger at 64%; existing
custom profiles keep their derivation.

**For the historical v2.1.0 upgrade, restart Home Assistant, refresh and
export the cards, then replace the complete saved Manual-card YAML.** Earlier V2
revisions are superseded by revision 9. Existing v2.1.0-rc.1 revision-9 cards remain
compatible with the final version and need no extra export solely for the version
bump. See [HACS and Updates](HACS-and-Updates#v210-update) and
[Generated Dashboards](Generated-Dashboards#v210-card-update).

<a id="v2012--maintenance-update"></a>

## Previous release: v2.0.12 — Maintenance Update

![Humidity Intelligence v2.0.12 release header celebrating repository-level HACS inclusion](https://raw.githubusercontent.com/senyo888/Humidity-Intelligence/main/assets/release_banner/v2.0.12_release.png)

Version v2.0.12 uses Home Assistant local time for configured time gates, makes timer
countdown publication lifecycle-safe, and extends the existing release-check contract
through v2.0.12. Manual override hands ordinary outputs back without resetting them,
while retaining the CO emergency ventilation exception. Setup assistance supports
Home Assistant 2026.9 child-device Area inheritance. Generated-card bytes are unchanged;
no Manual-card re-export is required. See [the update checklist](Release-Validation-for-Users#v2012-update-validation).

## v2.0.11 — Poetic Justice

![Humidity Intelligence v2.0.11 Poetic Justice release banner](https://raw.githubusercontent.com/senyo888/Humidity-Intelligence/main/assets/release_banner/v2.0.11_release.png)

Poetic Justice restores the familiar centred Stability Score preview presentation
while preserving deterministic control, backend authority, entity IDs and states,
and service names. Its matching tag and non-prerelease GitHub Release are published,
and it is available through the HACS default integration listing.

## v2.0.10 — The Simple Reason

![Humidity Intelligence v2.0.10 release banner](https://raw.githubusercontent.com/senyo888/Humidity-Intelligence/main/assets/release_banner/v2.0.10_release.png)

[![Latest Release](https://img.shields.io/github/v/release/senyo888/Humidity-Intelligence?display_name=tag&sort=semver)](https://github.com/senyo888/Humidity-Intelligence/releases) [![Project Site](https://img.shields.io/badge/Project%20Site-GitHub%20Pages-5aa8d6)](https://senyo888.github.io/humidity-intelligence/) [![License](https://img.shields.io/github/license/senyo888/Humidity-Intelligence)](https://github.com/senyo888/Humidity-Intelligence/blob/main/LICENSE) [![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/senyo888) [![Star Humidity Intelligence](https://img.shields.io/badge/Star%20%2F%20Support-Humidity%20Intelligence-2ea44f?logo=github&logoColor=white)](https://github.com/senyo888/humidity-intelligence)

v2.0.10 is **The Simple Reason** release: deterministic control remains authoritative,
while backend-owned explanations and humidifier device-condition wording are clearer
throughout the V2 UI. The matching tag and non-prerelease GitHub Release are
published.

Use this manual when you want to:

- ask for help
- download diagnostics
- walk through configuration
- understand why a control decision happened
- understand why environmental stability matters
- understand generated dashboards
- handle air-quality and carbon-monoxide safety boundaries
- troubleshoot HACS update visibility
- find quick answers to common questions

This manual is written for people who already know their way around Home Assistant. It
keeps the explanations practical, avoids hidden assumptions, and always points back to
the repository when behavior matters.

## Start Here

- [Getting Help](Getting-Help)  
  What to include when opening a support issue.

- [Diagnostics and Support Bundle](Diagnostics-and-Support-Bundle)  
  How to download Home Assistant diagnostics and what it helps maintainers see.

- [Generated Dashboards](Generated-Dashboards)  
  How generated cards, dashboard exports, and optional frontend cards fit together.

- [Stability Score](Stability-Score)
  Understand the score, evidence, recent movement and history.

- [Output Monitoring](Output-Monitoring)
  Configure optional device observation and the adaptive Outputs view.

- [Migration Guide — V1 to V2](Migration-Guide-V1-to-V2)
  Replace the template-based V1 backend with the structured integration.

- [UI Gallery](UI-Gallery)
  Browse reusable mobile, tablet, and legacy-compatible Humidity Intelligence card examples.

- [Services Reference](Services-Reference)
  Compact service guidance for dashboard exports, diagnostics, validation, runtime pause/resume, visual alert tests, and local HI snapshots.

- [HACS and Updates](HACS-and-Updates)  
  What to check when Home Assistant or HACS still shows an older version.

- [FAQ](FAQ)  
  Short answers to common questions.

## User Guides

- [Configuration Walkthrough](Configuration-Walkthrough)
  A practical first-install and options-flow guide.

- [Understanding Control Decisions](Understanding-Control-Decisions)
  How HI chooses one explainable lane per cycle.

- [Why Environmental Stability Matters](Why-Environmental-Stability-Matters)
  Why humidity, condensation, dry air, sleep comfort, and property protection
  matter in a real home.

- [Air Quality and CO Safety](Air-Quality-and-CO-Safety)
  How AQ support fits into HI, including carbon-monoxide safety responsibilities.

- [Troubleshooting Generated UI](Troubleshooting-Generated-UI)
  What to check when generated cards, chips, or exports look wrong.

- [Release Validation for Users](Release-Validation-for-Users)
  A user-safe checklist after updating.

## Source Of Truth

This Wiki explains Humidity Intelligence in practical user language.

Runtime behavior, entity semantics, generated dashboard logic, diagnostics, services,
release state, and migration requirements live in the repository source,
`README.md`, `docs/`, `ui-gallery/`, `manifest.json`, `hacs.json`, and release notes.

When the manual and repository source need alignment, the repository source carries the
current truth and a documentation issue helps bring the manual back into sync.

---

| Previous | Next |
| :-- | --: |
| [Release Validation for Users](Release-Validation-for-Users) | [Getting Help](Getting-Help) |

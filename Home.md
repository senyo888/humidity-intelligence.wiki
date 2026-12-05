![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Humidity Intelligence Manual

Welcome to the Humidity Intelligence support manual.

Humidity Intelligence is a deterministic environmental control engine for Home
Assistant. The README is still the best place to start if you are installing the
integration or checking the current release. This Wiki is for the longer, practical
guides that help once you are using it in a real Home Assistant home.

## Coming in v2.2 · Ventilation Guidance

The v2.2 release candidate adds room-by-room advice to the dashboard. The centred logo shows when a room could benefit from outdoor air, when it is better to wait and when an open window or exterior door may need closing. Read the room behind the headline, compare indoor and outdoor conditions on the indoor target graph, or add the standalone HI Ventilation Guidance card to your dashboard. [See the illustrated logo and card guide](Ventilation-Guidance)

![HI Ventilation Guidance card with house and outdoor readings.](assets/ui-v2.2/standalone.png)

## Using the current Stable release · v2.1.3

On Mobile and Tablet, you can choose each monitor’s VOC index, the concentration averages or both. Both layouts use revision 27. After upgrading, replace saved cards at revision 26 or earlier, including those from the final RC. See [Air Quality in Focus](V2.1.3) for settings, card replacement and rollback guidance. The [published releases](https://github.com/senyo888/humidity-intelligence/releases) show which version is available.

<a id="the-v21-story"></a>
<a id="v211--single-level-dashboards-and-clearer-update-status"></a>
<a id="v210--stability-score"></a>
<a id="previous-release-v210--stability-score"></a>
<a id="v2012--maintenance-update"></a>
<a id="previous-release-v2012--maintenance-update"></a>
<a id="v2011--poetic-justice"></a>
<a id="v2010--the-simple-reason"></a>

[Earlier releases and upgrade notes](https://github.com/senyo888/humidity-intelligence/blob/main/CHANGELOG.md)

[![Latest Release](https://img.shields.io/github/v/release/senyo888/Humidity-Intelligence?display_name=tag&sort=semver)](https://github.com/senyo888/Humidity-Intelligence/releases) [![Project Site](https://img.shields.io/badge/Project%20Site-GitHub%20Pages-5aa8d6)](https://senyo888.github.io/humidity-intelligence/) [![License](https://img.shields.io/github/license/senyo888/Humidity-Intelligence)](https://github.com/senyo888/Humidity-Intelligence/blob/main/LICENSE) [![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/senyo888) [![Star Humidity Intelligence](https://img.shields.io/badge/Star%20%2F%20Support-Humidity%20Intelligence-2ea44f?logo=github&logoColor=white)](https://github.com/senyo888/humidity-intelligence)

## Start Here

- [Getting Help](Getting-Help)  
  What to include when opening a support issue.

- [Diagnostics and Support Bundle](Diagnostics-and-Support-Bundle)  
  How to download Home Assistant diagnostics and what it helps maintainers see.

- [Set up Ventilation Guidance](Configuration-Walkthrough#add-window-and-exterior-door-advice-in-v22)
  Connect your outdoor readings and choose which rooms to include.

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

- [Marketplace, HACS and Updates](HACS-and-Updates)
  What to check when Marketplace, HACS or Home Assistant still shows an older version.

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

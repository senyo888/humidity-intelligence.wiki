![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Humidity Intelligence Manual

Humidity Intelligence coordinates humidity and air quality in Home Assistant. Use this manual to set up sensors, read a dashboard and understand why HI chose a response.

## HI MCP · v2.3.0 · Current Stable

In signed-in Assist, try a room you’ve shared. Ask “Would opening a window in the study help?” You can then ask HI to explain the recommendation in more detail. The six optional tools explain the evidence HI already has. Asking leaves the controls alone.

**[Join the HI MCP discussion](https://github.com/senyo888/humidity-intelligence/discussions/181)** · Share the question you asked, what helped or where HI lost the thread. Leave out personal details.

**[Choose how to ask HI](HI-MCP)** · [Check a reply](HI-MCP#check-a-reply) · [Upgrade your cards](Generated-Dashboards#v23-cards)

[v2.3.0](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.3.0) was published on 20 December 2026. It requires Home Assistant 2026.12.2 or newer. Replace Mobile and Tablet layouts at revision 73 or earlier with complete revision 74 exports. Keep the v2.2.0 standalone Ventilation Guidance card.

## Previous release · v2.2.0 · Ventilation Guidance

Tap the centred HI logo on Mobile or Tablet to compare rooms. Hold and release it to pause or resume window advice. Optional contacts help HI follow an opening and suggest when to close it. [Illustrated logo and standalone card guide](Ventilation-Guidance)

For homes still on [v2.2.0](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.2.0), see the [revision 66 card guide](Generated-Dashboards#v22-cards).

For installations still on v2.1.3, the [Air Quality in Focus guide](V2.1.3) covers VOC settings and revision 27 cards.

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

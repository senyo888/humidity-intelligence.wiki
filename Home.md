![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Humidity Intelligence Manual

Welcome to the Humidity Intelligence support manual.

Humidity Intelligence is a deterministic environmental control engine for Home
Assistant. The README is still the best place to start if you are installing the
integration or checking the current release. This Wiki is for the longer, practical
guides that help once you are using it in a real Home Assistant home.

## Coming in v2.2 · Ventilation Guidance

The centred logo shows when a room could benefit from outdoor air, when it is better to wait and when an open window or exterior door may need closing. Read the room behind the headline, compare indoor and outdoor conditions on the indoor target graph, or add the standalone HI Ventilation Guidance card to your dashboard. [See the illustrated logo and card guide](Ventilation-Guidance)

![HI Ventilation Guidance card with illustrative house and outdoor readings.](assets/ui-v2.2/standalone.png)

## v2.1.3 — Air Quality in Focus

On Mobile and Tablet, you can choose each monitor’s VOC index, the concentration averages or both. Both layouts use revision 27. After upgrading, replace saved cards at revision 26 or earlier, including those from the final RC. See [Air Quality in Focus](V2.1.3) for settings, card replacement and rollback guidance. The [published releases](https://github.com/senyo888/humidity-intelligence/releases) show which version is available.

## Previous release · v2.1.2 — Home Assistant 2026.11 Harmonization

Smaller Marketplace downloads, consistent air-quality units and clearer update
status build on the continuing V2.1 Stability Score experience. CO emergency
remains the highest-priority lane; missing or invalid clearance evidence keeps an
active emergency latched.

See [v2.1.2 release and upgrade guidance](V2.1.2). On Home Assistant 2026.11+, use
**Settings → Marketplace**; earlier supported versions retain HACS. Install the
complete package and fully restart Home Assistant. Both V2 layouts used revision 16 in v2.1.2; from beta.1 revision 14, v2.1.1 or earlier
cards, refresh/export and replace the complete saved Manual-card YAML. Optional
unconfigured sources are removed from generated JavaScript as well as YAML. Review sensor units and mappings before updating.
Restart clears in-memory Stability history.

The final corrected package passed its own Stable-instance test: 13 passes,
3 explained warnings and no failures. Both saved revision-16 layouts showed
**UI current**. The merged main source has the same tested component bytes;
earlier Lab results retain their original package scope. Final stable
Marketplace discovery and installation remain separate checks.

**[V2.1.2](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.2)** was published on 8 November 2026. Verify the offered version and loaded version separately.

Thanks to [@Slaybcn](https://github.com/Slaybcn) for reporting the installation
failure and sharing logs in [#145](https://github.com/senyo888/humidity-intelligence/issues/145),
and to [@Thorsten1982](https://github.com/Thorsten1982) for confirming the same issue.

<a id="v211--single-level-dashboards-and-clearer-update-status"></a>
<a id="v210--stability-score"></a>
<a id="previous-release-v210--stability-score"></a>

## The V2.1 story

| Release | What it introduced | Details |
| --- | --- | --- |
| v2.1.2 — 8 November 2026 | Home Assistant 2026.11 Harmonization | [Changes and upgrade guide](V2.1.2) |
| v2.1.1 — 24 October 2026 | Single-level dashboards and update clarity | [Upgrade guide](V2.1.1) · [Release](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.1) |
| v2.1.0 — 12 October 2026 | Stability Score, its supporting evidence and optional output monitoring | [Stability Score](Stability-Score) · [Release](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.0) |

V2.1.0 was published at 17:28 UTC from immutable commit
`6da820967173d3d29910c909a3a2a688965aa3ac`. Its revision-9 card compatibility remains
historical; follow the guidance for the version you install.

<a id="v2012--maintenance-update"></a>
<a id="previous-release-v2012--maintenance-update"></a>
<a id="v2011--poetic-justice"></a>
<a id="v2010--the-simple-reason"></a>

For older releases, use the [complete changelog](https://github.com/senyo888/humidity-intelligence/blob/main/CHANGELOG.md)
or [GitHub release history](https://github.com/senyo888/humidity-intelligence/releases).

[![Latest Release](https://img.shields.io/github/v/release/senyo888/Humidity-Intelligence?display_name=tag&sort=semver)](https://github.com/senyo888/Humidity-Intelligence/releases) [![Project Site](https://img.shields.io/badge/Project%20Site-GitHub%20Pages-5aa8d6)](https://senyo888.github.io/humidity-intelligence/) [![License](https://img.shields.io/github/license/senyo888/Humidity-Intelligence)](https://github.com/senyo888/Humidity-Intelligence/blob/main/LICENSE) [![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/senyo888) [![Star Humidity Intelligence](https://img.shields.io/badge/Star%20%2F%20Support-Humidity%20Intelligence-2ea44f?logo=github&logoColor=white)](https://github.com/senyo888/humidity-intelligence)

Use this manual when you want to:

- ask for help
- download diagnostics
- walk through configuration
- understand why a control decision happened
- understand why environmental stability matters
- understand generated dashboards
- handle air-quality and carbon-monoxide safety boundaries
- troubleshoot Marketplace or HACS update visibility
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

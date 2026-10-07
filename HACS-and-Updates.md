![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# HACS and Updates

HACS update visibility can lag behind GitHub release state. When Home Assistant still
shows an older Humidity Intelligence version, start with the update path Home Assistant
and HACS can actually see.

[![Open your Home Assistant instance and open Humidity Intelligence inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=senyo888&repository=humidity-intelligence&category=integration)

Humidity Intelligence is included in the HACS default integration repository. The
button opens its HACS entry; select **Download** or **Update** there. It does not install
or restart Home Assistant automatically.

## Current candidate boundary

Published Stable is v2.0.12. The v2.1.0-beta.12 source candidate updates the Autumn
target band and recent Stability movement, with UI revision 7 for both V2 layouts.
A source push does not create a GitHub Release or HACS update. After any authorized
candidate installation, fully restart Home Assistant and verify
the loaded package, regenerate and replace changed Manual cards, and refresh the
frontend. No configuration migration is required. Restart/reload resets in-memory
Stability history. See
[candidate validation](Release-Validation-for-Users#v21-candidate-checks).

## First Checks

Check:

- the installed Humidity Intelligence version in Home Assistant
- the latest GitHub release
- whether Humidity Intelligence appears in the HACS Integrations list
- whether HACS has refreshed repository information
- whether Home Assistant has been restarted after install/update

Latest releases:

[Humidity Intelligence releases](https://github.com/senyo888/humidity-intelligence/releases)

The repository may stage a newer `manifest.json` version before a GitHub release is
published. GitHub Releases records publication; HACS shows offered versions, while Home Assistant
loader diagnostics establish the loaded integration identity.

For v2.0.8, the repository metadata may show Home Assistant Core `2026.7`
percentage-unit compatibility before the matching GitHub Release is visible. After
installing and restarting, computed humidity, target, drift, and delta sensors should
keep the same entity IDs, values, diagnostics meaning, and generated-card display
behavior.

## After The V2.0.9 Update

After HACS offers v2.0.9 and the matching GitHub Release is published:

1. update or re-download the integration through HACS
2. perform a full Home Assistant restart
3. refresh or re-export generated cards where relevant
4. verify new JSON and card YAML under
   `/config/humidity_intelligence/exports/` and
   `/config/humidity_intelligence/ui/`
5. update any file-sensor, script, shell-command, or support-tool consumers that
   still point at a retained config-root file
6. run `self_check` or `v205_release_check` and review the fresh output before
   cleaning up a legacy file

HACS availability follows the matching GitHub Release and HACS refresh state rather
than repository metadata alone.

## v2.0.10 Update Impact

v2.0.10 was published as a Stable GitHub Release and tag. HACS visibility can
lag behind GitHub publication, so install the exact
`custom_components/humidity_intelligence/` package through HACS when it is offered and
fully restart Home Assistant. Do not copy the repository root into
`custom_components`; docs, tests, site sources, workflows, and gallery examples are
not part of the installable payload.

The release requires no config-entry, entity-registry, stored-data, threshold,
lane-order, or service-name migration. It adds humidifier-output reconciliation and
the additive `display_reason` presentation contract. The V2 one-row card change
requires `refresh_ui`, a fresh card export, complete Manual-card YAML replacement,
and a frontend refresh if cached.

`create_dashboard` remains registered for call compatibility but no longer creates,
replaces, or removes a Home Assistant dashboard. Use `refresh_ui`, then `dump_cards`
or `view_cards`, and paste the complete export into a Home Assistant Manual card.
Existing dashboards and legacy identifiers are retained.

## v2.0.11 — Poetic Justice Published Stable

v2.0.11 was published on 11 August 2026 with an immutable tag. Humidity
Intelligence is available through the HACS default integration listing. Check the
version HACS offers and the version Home Assistant reports after restart.

After v2.0.11 is installed, perform a full Home Assistant restart because
the manifest and release-check service code changed. Then run `refresh_ui`, create a
fresh `dump_cards` or `view_cards` export, replace the complete YAML in the existing
Manual card, and refresh the frontend if cached.

The release corrects the generated V2 Stability Score preview presentation. It
changes no deterministic lane, output, entity ID or state, configuration, stored data,
or service name, and requires no config-entry, entity-registry, threshold,
lane-order, or dashboard-registration migration.

## v2.0.12 Update

For the latest published Stable version, check [GitHub Releases](https://github.com/senyo888/Humidity-Intelligence/releases/latest)
and the versions offered in HACS. Source metadata alone does not establish publication.

After installing v2.0.12, perform a full Home Assistant restart and wait for startup to
complete. Confirm the HI entry is loaded and its entities and services are registered.
In native diagnostics, verify both loader identity fields:

- `custom_components.humidity_intelligence.version`
- `integration_manifest.version`

HI's `data.integration.integration_version` rereads the manifest on disk; it is a
cross-check, not independent proof that Home Assistant loaded that package. Then run
`v205_release_check` and review its report. Native diagnostics retain schema `1`.

**Restart evidence:** the exact final v2.0.12 package registered after one completed
restart in the observed beta.4-to-Stable update. Two completed restarts were part of
the approved beta.4 candidate-validation procedure, not a permanent Stable installation
rule. This result is not a guarantee for every starting version or installation method.

If registration is incomplete, capture setup errors and check for duplicate HI domains
before deciding on another restart. Keep rollback copies outside `custom_components`;
do not restart repeatedly without investigating the setup failure.

No Manual-card re-export is required for v2.0.12 because generated-card bytes are
unchanged. No config-entry, entity-registry, stored-data, threshold, lane-order,
service-name, or dashboard migration is required. For upgrades crossing v2.0.9,
external report/card consumers still need the owned-directory migration described above.

## If HACS Still Shows An Older Version

Try this sequence:

1. Open HACS.
2. Open the Humidity Intelligence integration entry.
3. Use the HACS option to update or refresh repository information if available.
4. Re-check the version HACS offers.
5. Download/update through HACS.
6. Restart Home Assistant after the update.
7. Check the integration version again.

Always perform a full Home Assistant restart after replacing the integration package.
A config-entry reload alone cannot activate newly installed Python modules or changed
service schemas; use entry reload only after the updated package code is already
loaded.

When the GitHub release exists and Home Assistant still offers an older version, stale
local HACS/Home Assistant update state is the most useful first thing to clear.

## What To Include In A HACS Issue

Include:

- version shown by GitHub releases
- version shown by HACS
- version shown by Home Assistant after restart
- whether HACS repository information was refreshed
- whether the integration was re-downloaded or updated
- whether Home Assistant was restarted after the update
- native Home Assistant diagnostics if available

## Keep The Evidence Clean

Use a careful sequence before changing files by hand:

- collect version evidence before removing the integration
- let HACS manage files for HACS-managed installs
- handle dashboard symptoms through the generated-UI path
- handle runtime symptoms through diagnostics and reason text

Keep the evidence simple: GitHub release version, HACS offered version, Home Assistant
installed version, and what refresh/restart steps were tried.

## Source Of Truth

GitHub release pages, `manifest.json`, `hacs.json`, and repository release notes carry
release/package truth. This Wiki explains the support path.

---

| Previous | Next |
| :-- | --: |
| [Services Reference](Services-Reference) | [FAQ](FAQ) |

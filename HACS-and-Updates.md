![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Marketplace, HACS and Updates

**[v2.3.0 — HI MCP](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.3.0)** is the current Stable release. Home Assistant **2026.12.2 or newer** is required, including for manual installation.

1. Back up Home Assistant, the package, settings and saved cards before updating Core. Review [HI MCP access and room sharing](HI-MCP) for each connection.
2. Open **Settings → Marketplace** and find **Humidity Intelligence**. Verify the version offered before installing. Refreshing the listing only checks availability.
3. After updating, restart Home Assistant and verify the loaded version is 2.3.0. Stability Score sampling starts over. Reconnect and approve each shared device connection you intend to keep.
4. Refresh the HI mappings. Replace complete Mobile and Tablet layouts through revision 73 with [revision 74 exports](Generated-Dashboards#v23-cards). Keep the v2.2.0 standalone Ventilation Guidance card.

[Upgrade and verification](https://github.com/senyo888/humidity-intelligence/blob/main/docs/releases/v2.3.0.md#upgrade-and-verification) · [Rollback](https://github.com/senyo888/humidity-intelligence/blob/main/docs/releases/v2.3.0.md#rollback)

Before downgrading from v2.3.0, remove HI from explicit agent and server API selections, preserving unrelated tools. Clear HI grants, disable the relevant options and disconnect shared clients before restoring the matched package, configuration and saved cards. Restart, verify the installed version and check other tools. Shared devices need fresh approval on versions that support sharing.

## Earlier releases

On Home Assistant 2026.11+, open **Settings → Marketplace**. Earlier supported
versions use HACS. Repository refresh checks metadata; it does not install a
package or prove loaded identity. V2.1.2 supplies the named component ZIP instead
of the full repository archive. Existing tags retain their delivery limitations;
see [exact-tag recovery](https://github.com/senyo888/humidity-intelligence/blob/main/docs/release-packaging.md#earlier-versions-and-current-evidence-limits).

For v2.1.3, restart after installing the complete package, refresh mappings, re-export the layouts you use and replace the entire saved card at revision 26 or earlier. Mobile and Tablet use revision 27. When upgrading to v2.2.0, follow [Generated Dashboards](Generated-Dashboards#v22-cards) for revision 66 and the standalone card.

The following HACS button is for installations that still use HACS:

[![Open your Home Assistant instance and open Humidity Intelligence inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=senyo888&repository=humidity-intelligence&category=integration)

Humidity Intelligence is included in the HACS default integration repository. The
button opens its HACS entry; select **Download** or **Update** there. It does not install
or restart Home Assistant automatically.

<a id="v211-update"></a>

## Historical v2.1.1 Update

**[v2.1.1](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.1)**
was published on 24 October 2026. Check that HACS offers **v2.1.1** before downloading.
See [complete changes and compatibility](V2.1.1). A repository-information refresh
checks metadata; it does not install the package or establish loaded identity.

To update:

1. Keep a restorable backup of the complete prior package, relevant entry settings,
   monitoring custody and saved dashboard/card YAML. Keep package backups outside
   `custom_components` so Home Assistant cannot discover a duplicate HI integration.
2. Update the complete integration through HACS, then **fully restart Home Assistant**.
   A config-entry reload cannot activate newly installed Python or manifest metadata.
3. Wait for startup, confirm the entry and entities/services are registered, and check
   native diagnostics fields `custom_components.humidity_intelligence.version` and
   `integration_manifest.version` for the expected version. The on-disk manifest alone
   does not prove loaded identity.
4. **For earlier V2 cards, run `refresh_ui`, export with `view_cards` or `dump_cards`,
   and replace the complete YAML in every saved Mobile/Tablet Manual card.** Refresh
   the browser or Companion app afterwards. Exporting a file or refreshing the client
   alone cannot replace old saved YAML.
5. Check the revision footer and the [post-update checklist](Release-Validation-for-Users#v211-update-validation).

Both V2 layouts use revision **13**, superseding revisions 1–12. Existing beta.4 and
RC.1 revision-13 cards remain compatible and need no extra export solely for the final
version bump. Earlier saved V2 cards need complete replacement. See
[Generated Dashboards](Generated-Dashboards#v211-card-update).

No V2 configuration, stored-data or entity-registry migration is required. Restart or
entry reload resets the in-memory Stability history and starts collection again.
Installing the final package is a separate operation from completing earlier candidate validation;
an earlier package's report does not establish that the final version is loaded.

## Manual Package Update

For a manual installation, replace only the complete
`custom_components/humidity_intelligence/` component directory. Do not copy the
repository root or create a nested `humidity_intelligence/custom_components` tree.
The repository also contains documentation, tests and site sources outside the
installable package. Template-based V1 users must follow the
[V1-to-V2 migration guide](Migration-Guide-V1-to-V2).

Back up the existing component outside `custom_components`, replace it as one coherent
package, and **fully restart Home Assistant**. Verify the loaded version. For v2.3.0, follow the
[revision 74 card instructions](Generated-Dashboards#v23-cards). Existing V2
configuration entries and entity IDs remain; a config-entry reload alone is insufficient.

Before downgrading from v2.3.0, [withdraw HI access](https://github.com/senyo888/humidity-intelligence/blob/main/docs/mcp-answers.md#stop-access-or-roll-back).
Restore the matching package, configuration and saved cards. Restart Home Assistant. If downgrading across custom monitoring meanings, restore
matching entry settings and monitoring custody as well, even when the meaning library
is empty; see [Output Monitoring](Output-Monitoring#rollback).

<a id="v210-update"></a>

### Historical v2.1.0 update

V2.1.0 was published on 12 October 2026. Its V2 layouts used revision 9, superseding
1–8; v2.1.0-rc.1 revision-9 cards stayed compatible with that final version. V1 Mobile
needed fresh YAML if it lacked the RC's Drift detail fix. These are historical
compatibility facts. Follow the guide for the version you install; the v2.1.1 steps above remain historical.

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

<details>
<summary>Earlier release compatibility and migration history</summary>

These records describe the named older releases. For the current package and card
refresh, use the [v2.1.2 update sequence](V2.1.2#updating-and-rollback).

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

</details>

## If HACS Still Shows An Older Version

Check discovery first:

1. Open HACS.
2. Open the Humidity Intelligence integration entry.
3. Use the HACS option to update or refresh repository information if available.
4. Re-check the version HACS offers.

If the intended version is still absent, record the GitHub release version and HACS's
offered version separately. Reinstalling an older offer does not verify pickup of the
new release.

Once HACS offers the intended version and you choose to install it, download/update
through HACS, fully restart Home Assistant, and verify the loaded identity using the
[v2.1.2 update steps](V2.1.2#updating-and-rollback).

Always perform a full Home Assistant restart after replacing the integration package.
A config-entry reload alone cannot activate newly installed Python modules or changed
service schemas; use entry reload only after the updated package code is already
loaded.

GitHub publication and HACS discovery are separate observations. A metadata refresh
does not install a package or prove which Python code Home Assistant has loaded.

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

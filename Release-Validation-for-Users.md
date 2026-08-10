![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Release Validation for Users

This page is a user-safe checklist for after updating Humidity Intelligence.

The maintainer release process stays in the repository release governance, version
metadata, validation gates, and maintainer approval. This page gives users a safe
post-update checklist.

The v2.0.9 package changes generated-artifact paths and external writer authority
without changing stored HI configuration, entity semantics, or deterministic lane
ordering. Use the guidance below after installing v2.0.9, and treat GitHub Releases,
HACS, and the version shown by Home Assistant after restart as the publication and
installed-package records.

For published v2.0.10, perform a full Home Assistant restart, then expect clearer
backend-owned reason text, deterministic humidifier-output reconciliation, and
refreshed V2 cards. Configuration, stored data, entity identity and state, lane order,
thresholds, and service names remain compatible. Existing Manual cards must be
refreshed and replaced from a fresh export; `create_dashboard` returns Manual-card
guidance and performs no dashboard writes.

## v2.0.11 — Poetic Justice Maintenance Candidate

The repository may carry v2.0.11 candidate metadata before a release is published.
v2.0.10 remains the published Stable release until a matching v2.0.11 GitHub Release
exists and HACS offers the update.

After v2.0.11 is published and installed:

1. confirm that HACS offered v2.0.11
2. perform a full Home Assistant restart; a config-entry reload is not sufficient
3. confirm that Home Assistant reports v2.0.11 after restart
4. run `refresh_ui`
5. create a fresh `dump_cards` or `view_cards` export
6. replace the complete YAML in the existing Manual card
7. refresh the browser or app frontend if cached
8. confirm that the Stability Score preview circle and wording are centred and that
   the card still reflects backend truth

The Stability Score correction is presentation-only. The card remains passive and
does not calculate or influence a score. No config-entry, entity-registry, stored-data,
threshold, lane-order, service-name, or dashboard-registration migration is required.

## After Updating

Check:

1. HACS or your install method shows the expected version.
2. Home Assistant has been restarted after the update.
3. Humidity Intelligence loads under **Settings -> Devices & services**.
4. Main HI entities are available.
5. The generated dashboard still renders.
6. The reason panel matches the active runtime state.
7. Native diagnostics can be downloaded if support is needed.

## HACS Visibility

If HACS still shows an older version:

1. refresh HACS repository information
2. re-check the offered version
3. update or re-download through HACS
4. restart Home Assistant
5. check the installed version again

See [HACS and Updates](HACS-and-Updates) for the longer support path.

## V2.0.9 Generated-Artifact Migration

After installing the v2.0.9 package and fully restarting Home Assistant:

1. run the required writer action from an authenticated admin UI or API session
2. verify fresh JSON under `/config/humidity_intelligence/exports/` or card YAML under
   `/config/humidity_intelligence/ui/`
3. back up file-sensor, shell-command, script, or support-tool consumer definitions
4. update each consumer to the verified owned-directory path
5. explicitly disable the old config-root consumer

Registered dashboards remain under `/config/dashboards/<url_path>.yaml`.
Multi-entry card exports use entry-qualified filenames, so follow the newest
notification rather than inferring a path.

Migration is non-destructive: HI does not dual-write, move, copy, symlink, or
automatically delete legacy root JSON/YAML. Those files remain readable and may be
stale.

Rollback restores the complete prior integration package and the backed-up consumer
paths, followed by another full Home Assistant restart. Owned-directory artifacts are
retained; rollback does not move them back to the config root or refresh a legacy
root file.

## Inspect Before Sharing

The optional
[HI Support Bundle Inspector](https://senyo888.github.io/humidity-intelligence/inspector/)
is a browser-local preflight for supported diagnostics and support files. Select the
file in your browser, review the reduced advisory summary and privacy warnings, then
copy only the bounded handoff you intend to share.

The Inspector does not replace Home Assistant or Humidity Intelligence runtime
checks. It helps you inspect a file before sharing; it does not upload the selected
diagnostic content or store it in browser storage.

## Dashboard Validation

After an update that touches generated cards, options, frontend dependencies, or output
details:

1. run the supported card export or refresh flow
2. update Manual card YAML if you use Manual cards
3. reload the dashboard
4. clear browser/app cache if stale UI remains
5. check that chips and reason text reflect backend truth

Generated dashboards stay useful when they mirror backend state. If the dashboard looks
more confident than the runtime state, report it.

For v2.0.8 generated-card changes, expect the default V2 control row to show the
passive Stability preview badge instead of the old Pause LIVE tile. Refresh or
re-export generated cards and update pasted Manual-card YAML if the dashboard still
shows the older surface.

## Home Assistant 2026.7 Percentage Units

v2.0.8 updates computed humidity, target, drift, and delta sensors to use Home
Assistant's `UnitOfRatio.PERCENTAGE` unit enumerator on Core `2026.7`, with a legacy
`%` fallback for older supported Core versions.

This is a compatibility update, not a new entity contract. After restart, the same HI
humidity, target, drift, and delta entities should keep their existing entity IDs,
values, lane behavior, diagnostics meaning, and generated-card display behavior.

If a percentage sensor looks wrong after updating, check the installed HI version, Home
Assistant version, entity availability, and native diagnostics before changing
configuration.

## Level Display Labels

If you use custom household level names, review **Options -> Zones -> Level display
labels** after updating.

These labels are display-only:

- they affect configuration text, diagnostics/support summaries, and generated-card
  labels
- they fall back to `Level 1` and `Level 2` when left empty
- entity IDs, helpers, zones, outputs, and runtime lanes keep their existing
  identities

If you change the labels and use pasted Manual cards, regenerate the card YAML and
update the Manual cards so the dashboard text matches the saved configuration.

## Runtime Sanity

Check the normal surfaces you already trust:

- active lane or mode
- reason text
- gate status
- configured outputs
- unavailable configured entities
- diagnostics warnings

Normal user validation works through ordinary runtime surfaces. Keep safety and
emergency scenarios real-world safe; diagnostics and reason text are the right support
path for concerns.

## Diagnostics

If anything looks wrong, download native Home Assistant diagnostics before making lots
of changes. Diagnostics preserve the useful support snapshot:

- versions
- configured entities
- active lane/mode
- reason text
- gates
- output state
- generated card summary
- unavailable or unknown configured entities

See [Diagnostics and Support Bundle](Diagnostics-and-Support-Bundle).

## Local HI-Only Snapshots

Advanced maintainers may use HI's package-local snapshot support where available.

Remember:

- it is local to the HI package
- it supports package-level validation and rollback preparation
- Home Assistant backups remain the right tool for whole-instance protection
- HACS continues to own HACS-managed updates
- restore work remains an explicit maintainer action

## When To Open An Issue

Open an issue if:

- the integration fails to load after restart
- expected HI entities are missing
- generated cards contain unresolved placeholders
- the dashboard contradicts backend reason text
- HACS/Home Assistant version state stays inconsistent after refresh/restart
- diagnostics show unavailable configured entities that need explanation

Include the native diagnostics file whenever practical.

---

| Previous | Next |
| :-- | --: |
| [Troubleshooting Generated UI](Troubleshooting-Generated-UI) | [Home](Home) |

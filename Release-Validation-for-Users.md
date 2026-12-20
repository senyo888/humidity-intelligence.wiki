![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Release Validation for Users

Check the [latest published release](https://github.com/senyo888/humidity-intelligence/releases/latest) for the version offered for download. Follow the steps below for the version you installed.

This page is a user-safe checklist for after updating Humidity Intelligence.

The maintainer release process stays in the repository release governance, version
metadata, validation gates, and maintainer approval. This page gives users a safe
post-update checklist.

## Checking v2.3.0 · HI MCP

For v2.3.0, check the loaded version, [revision 74 cards](Generated-Dashboards#v23-cards) and the [connection you enabled](HI-MCP#choose-one-connection). Try a dashboard definition and a live question separately. In signed-in Assist, ask about a shared room. Follow up with “Can you tell me more?” and check that the answer still refers to that room. For MCP or a shared device, send the full room question again. Compare the reason and any coverage warning with the card. Ask “Do any HI outputs need my attention?” Check maintenance notices separately from the number of diagnostic sources needing review. Confirm that unshared names stay private in both window advice and risk summaries. Check that revocation takes effect on the next read.

## Checking v2.2.0

For the previous Stable release, check version **2.2.0**, [revision 66](Generated-Dashboards#v22-cards) and the centred logo when guidance is enabled. The six read-only tools were introduced in v2.3.0.

## Checking v2.1.3

For this earlier package, verify that Diagnostics reports the loaded version as **2.1.3** and that Mobile and Tablet each report revision **27**. Refresh the mappings and replace saved cards at revision 26 or earlier, including final RC cards. For backup and export instructions, follow the [v2.1.3 replacement and rollback steps](V2.1.3#updating-and-rollback).

## Checking the v2.1.3 release candidate

For `2.1.3-rc.1`, check that the loaded integration reports that exact version and each saved V2 layout reports revision **26**. Back up your package and saved cards before upgrading. Follow the [candidate update and rollback steps](V2.1.3-Release-Candidate#updating-and-rollback) to refresh mappings and replace older cards. If you configure VOC indices, verify each labelled reading on the card and retain existing VOC concentration bindings.

## v2.1.2 Update Validation

Use the [v2.1.2 checklist](V2.1.2#update-and-verify) to verify package-manager
offering, loaded code, entities/services and saved-card compatibility separately.
Review `aq_inputs` for unsupported, invalid or missing readings. Both V2 layouts
use revision 16, superseding revisions 1–15. Earlier saved cards, including beta.1
revision 14, need fresh exports and complete replacement; existing revision-16
cards remain compatible.
An earlier beta report does not establish that final stable bytes are installed.

<a id="v211-update-validation"></a>

## Historical v2.1.1 Update Validation

[v2.1.1](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.1) was
published on 24 October 2026. Confirm that HACS offers the intended version. After
installing the complete package, perform a **full Home Assistant restart** and verify
both loader identity fields in [HACS and Updates](HACS-and-Updates#v211-update).
Earlier candidate reports do not establish final-package registration.

- Verify the loaded complete package identity and registration after restart.
- **For older V2 cards, run `refresh_ui`, export with `view_cards` or `dump_cards`,
  and replace the complete YAML in every saved Mobile/Tablet Manual card.** Save and
  refresh the frontend; verify revision 13, superseding revisions 1–12. Existing beta.4
  and RC.1 revision-13 cards remain compatible and need no extra export solely for the
  final version bump. See [Generated Dashboards](Generated-Dashboards#v211-card-update).
- Run `v205_release_check` from an authenticated admin session. Its historical name
  is unchanged; v2.1.1 accepts the v2.1.0 and v2.1.1 beta/rc/stable lines and validates native/adaptive Outputs
  according to configuration. Review warnings individually; unavailable is not healthy.
- Check the active target profile: Autumn is 50–60%, above 60% is above target and
  humidity danger remains at 64%. Custom 50–60% derives 67.5% high risk; it is a
  different profile. There is no new danger-threshold override.
- Compare recent net score movement and its actual reference time with the latest
  update colour. Expiry alone must not claim a new measured improvement. Use existing
  observations; do not seed scores or alter household humidity for this check.
- Confirm the headline, individual deductions, total and single calculation agree
  with backend evidence; read rounding, clamp and ceiling explanations separately.
- Check the existing score-history expander at narrow and wide widths, including
  real gaps, partial, empty and unavailable states. Restart/reload resets this
  history; never seed a live instance to simulate evidence.
- Hold Stability to disable and restore its display. Confirm the badge stays visible,
  tap still opens details, and the preference survives refresh for the same user and
  HI entry. Other accounts/entries and backend history/control must remain unaffected.
  Read/save failures need explicit status feedback rather than an apparent success.
- Verify existing native controls, touch/keyboard opening and dismissal, and
  optional monitoring/custom meanings without using a display check to actuate outputs.
- Keep exact source/package validation, user-reported behavior and fresh runtime
  observation separate.

Check collection progress toward 303 valid samples and coverage out of 432; the
sample count alone does not satisfy every evidence requirement. No configuration
or entity migration is required. When upgrading from before v2.1.0, the Autumn band
introduced in that release can change target-relative mould interpretation and
humidifier start/recovery. V2.1.1 retains those targets and thresholds. Canonical
tests, review, version/UI governance and explicit maintainer decisions determine
release readiness. HA Lab evidence is optional advisory context and cannot become
a release, promotion, tag, merge or publication gate.

Keep the prior complete package, entry settings, monitoring custody and saved cards
together for [rollback](HACS-and-Updates#v211-update). Package and dashboard rollback
are separate; restart/reload clears in-memory Stability history.

<details>
<summary>Earlier release validation records</summary>

These records retain their original version and card-compatibility scope. Use the
[v2.1.1 checklist](#v211-update-validation) for that historical release.

<a id="v21-candidate-checks"></a>
<a id="v210-update-validation"></a>

## Historical v2.1.0 validation

V2.1.0 used V2 revision 9, superseding 1–8; its RC.1 revision-9 cards remained compatible
with the final v2.1.0 version. Those reports retain their original package scope.
Use the [historical v2.1.1 checklist](#v211-update-validation) for that version, including revision 13.

## Earlier update context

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

## v2.0.11 — Poetic Justice Published Stable

v2.0.11 was published on 11 August 2026. Check the versions offered through the HACS
default integration listing.

After v2.0.11 is installed:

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

## v2.0.12 Update Validation

These checks describe v2.0.12. [GitHub Releases](https://github.com/senyo888/Humidity-Intelligence/releases/latest)
and HACS establish publication and update availability; source metadata alone does not.
After installing the package:

1. confirm that HACS offered the expected v2.0.12 version
2. perform a full Home Assistant restart; a config-entry reload is not sufficient
3. wait for startup to complete, confirm the entry is loaded and entities/services
   are registered, then verify both native diagnostic loader version fields listed
   in [HACS and Updates](HACS-and-Updates#v2012-update); retain schema `1`
4. run `humidity_intelligence.v205_release_check` and review the fresh report
5. observe an ordinary configured time-gate window and confirm the gate reason matches
   Home Assistant local time
6. start and cancel a normal pause timer and confirm `remaining` updates without the
   active lane/reason churning on countdown-only updates
7. confirm normal lane/reason truth and configured outputs remain aligned

No Manual-card re-export is required for v2.0.12 because generated-card bytes are
unchanged. No config-entry, entity-registry, stored-data, threshold, lane-order,
service-name, or dashboard migration is required.

The exact final package registered after one completed restart in the observed
beta.4-to-Stable update. Beta.4 used two completed restarts as a candidate-validation
procedure; this is not a permanent Stable installation rule. Keep disk inventory,
each restart's loaded identity, registration, and later runtime checks separate.
If registration fails, capture setup errors and investigate before another restart.

</details>

When checking Manual mode during an ordinary safe operating period, observe that
ordinary output control is handed back without resetting devices, the reason explains
Manual, and normal AUTO resumes when Manual is released. CO remains the configured
emergency ventilation exception; do not deliberately create a CO condition for testing.

## After Updating

Check:

1. HACS or your install method shows the expected version.
2. Home Assistant has been restarted after the update.
3. Humidity Intelligence loads under **Settings -> Devices & services**.
4. Main HI entities are available.
5. The generated dashboard still renders.
6. The reason panel matches the active runtime state.
7. Native diagnostics can be downloaded if support is needed.
8. `v205_release_check` accepts the installed version when release validation is
   requested.

## HACS Visibility

If HACS still shows an older version:

1. refresh HACS repository information
2. re-check the offered version

If the intended version is still absent, record the older offer; do not treat
reinstalling it as evidence that HACS has discovered the new release. Once the intended
version is offered and you choose to install it, update the complete package, fully
restart Home Assistant and verify the loaded identity.

See [HACS and Updates](HACS-and-Updates) for the longer support path.

## V2.0.9 Generated-Artifact Migration

For an upgrade from v2.0.8 or earlier, migrate any external consumers of legacy
config-root reports or cards. After installing the current complete package and
fully restarting Home Assistant:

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

V2.1.2 uses V2 UI revision **16**. Revisions 1–15, including beta.1 revision 14,
require fresh exports and complete saved-card replacement; existing revision-16
cards remain compatible. If exported YAML differs unexpectedly, check package identity, saved
Options, mappings and entry changes, then collect diagnostics. An older passive
Stability preview or Pause LIVE tile is not the current V2.1.2 card surface.

## Home Assistant 2026.7 Percentage Units

HI uses Home Assistant's `UnitOfRatio.PERCENTAGE` unit enumerator for computed
humidity, target, drift and delta sensors, with a legacy `%` fallback for older
supported Core versions. This compatibility behavior was introduced in v2.0.8.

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
- installed HI version and diagnostics schema
- release-check result when requested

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

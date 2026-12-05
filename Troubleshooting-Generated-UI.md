![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Troubleshooting Generated UI

[v2.1.2 Stable](V2.1.2) includes single-level exports, optional-reference corrections,
revision-16 cards and separate Marketplace/HACS update observations.

Generated dashboards are display surfaces. They should show what Humidity Intelligence
knows from backend telemetry, mappings, diagnostics, and runtime state.

If the UI looks wrong, start by separating three things:

- backend runtime truth
- generated card export state
- Home Assistant dashboard/browser cache state

That keeps a dashboard symptom from being misread as a control-engine failure.

If v2.2 shows **Last reported**, choose a room and open **Calculation and sample evidence** to see the affected reading. If the logo itself is missing, check guidance settings and the saved card revision. [Ventilation Guidance](Ventilation-Guidance)


## v2.1 score and history checks

Check the headline and the explanation separately: total deductions produce the
calculated score, while clamping, integer rounding and protective ceilings explain
the displayed score. A higher ceiling never raises a lower score. Missing arithmetic
or history stays unavailable; it should not be repaired with a card-side calculation.

Score history contains only retained ten-minute observations and resets on
restart/reload. Gaps and partial coverage are expected when observations are missing;
other badge charts can still have Recorder history. Open a fresh details snapshot
after new evidence arrives. If a dialog does not open, use Diagnostics more-info and
check [the current interaction contract](https://github.com/senyo888/humidity-intelligence/blob/main/docs/ui-interactions.md).

The UI revision indicator verifies rendered layout compatibility, not pasted-YAML
replacement, mapping freshness or cache clearance. Follow the full
[refresh/export sequence](Generated-Dashboards) for a changed card.

If Stability says **Disabled**, hold the badge to restore the score display. This
is your saved display preference for that HI entry; it does not stop collection,
history or control. Tap still opens details. **Display preference unavailable** or
**Save unconfirmed** means the choice could not be read or confirmed; check the
connection and retry. Do not treat those labels as a device fault or health result.

V2.1.2 uses V2 revision 16. Follow the [card update sequence](Generated-Dashboards#v212-card-update)
for revisions 1–15, including beta.1 revision 14; existing revision-16 cards remain compatible. Tap, Enter and
a short Space press open details; hold or hold Space changes presentation only.
Close, Escape and backdrop dismissal remain available.

## Quick Checks

1. Check the active HI runtime mode and reason text.
2. Check whether the relevant configured entities are available.
3. Run `refresh_ui`, then export with `view_cards` or `dump_cards`.
4. Replace the complete saved Manual-card YAML, save and reload the dashboard.
5. Clear browser or app cache if an old layout still appears.
6. Download native Home Assistant diagnostics if the issue continues.

## I Ran `dump_cards` But Cannot Find The File

Since v2.0.9, generated card YAML is written under:

```text
/config/humidity_intelligence/ui/
```

`dump_cards` does not post a completion path notification. In File Editor, expand
`humidity_intelligence`, then open `ui`. Refresh the File Editor tree or reopen the
add-on if it was already open when the export ran.

For a single-entry installation using the default basename, common files include:

```text
/config/humidity_intelligence/ui/humidity_intelligence_cards_v2_mobile.yaml
/config/humidity_intelligence/ui/humidity_intelligence_cards_v2_tablet.yaml
```

Multi-entry installations add an entry-qualified token, and a custom basename changes
the filename. Use `humidity_intelligence.view_cards` when you want the exact written
path posted in a persistent notification. First-run and relevant options regeneration
also post every exact path.

If no new file appears:

1. confirm you used an authenticated admin UI or API session
2. remember that `refresh_ui` updates the in-memory cache but does not write YAML
3. check the Home Assistant log for an export error
4. confirm you are looking under `/config/humidity_intelligence/ui/`, not `/config`

There is no config-root fallback.

## Old Layout Still Showing

This is usually one of:

- dashboard YAML still needs a fresh export
- Manual card YAML still needs the refreshed export pasted in
- browser/app cache is showing an older dashboard
- Home Assistant still needs to reload generated entity/card data

Try:

1. after loading the updated package, run `humidity_intelligence.refresh_ui`, then
   `dump_cards` or `view_cards` for an exact path notification
2. open the new file under `/config/humidity_intelligence/ui/`
3. replace the complete YAML in every affected saved Manual card
4. reload the dashboard
5. after package replacement, fully restart Home Assistant if updated Python/service
   behavior has not loaded; config-entry reload is suitable only after the updated
   package code is already active

The v2.0.9 migration does not dual-write, move, copy, symlink, or automatically delete
legacy config-root YAML. Those files are no longer refreshed by HI but remain readable
by external consumers. Verify the fresh owned-directory export first, update the
consumer path, then explicitly disable the stale root-path consumer.

## Manually Remove A Legacy Or Custom File

`purge_files` intentionally retains legacy config-root JSON/YAML, custom card exports,
custom reports, and release-check reports.

Before deleting one:

1. verify the replacement under `/config/humidity_intelligence/exports/` or
   `/config/humidity_intelligence/ui/`
2. back up and update any file sensor, shell command, script, or support-tool consumer
3. confirm the retained path is no longer being read
4. delete only that exact regular file using File Editor, Studio Code Server, Samba,
   or SSH
5. refresh the file view and verify the current card/report remains available

Do not delete an entire owned directory, use wildcards, follow a symlink/non-regular
object, or manually delete `/config/dashboards/<url_path>.yaml`. Manage registered
dashboards through Home Assistant; HI's file purge does not remove dashboards.
Deleting an otherwise unused retained file does not require a restart.

If a v2.0.8 dashboard still shows the old Pause LIVE tile, you are looking at stale
generated YAML or dashboard/browser cache. The default V2 control row should now use a
Stability badge backed by the current score and evidence. Its display controls do not
change environmental control.

## Missing Chips Or Rows

Missing optional UI is usually safer than fake UI.

For V2 humidity and temperature chips, v2.1.1 omits unconfigured levels and retains
configured sensors that become unavailable. Missing required mappings prevent a verified
export; adding a dummy second level does not fix the mapping.

Other optional rows can be hidden when disabled, outside the selected layout, or lacking
their required backend or diagnostics evidence. Check saved Options, diagnostics and a
fresh export to distinguish an unconfigured source from an unavailable configured source.

## Wrong Room, Zone, Or Source Label

Room, zone, source, and output labels should come from configured telemetry, mappings,
diagnostics, or backend truth.

Check:

- telemetry room labels
- level assignments
- zone room assignments
- output mappings
- diagnostics mapping summary
- generated card export after saving options

Use configured labels and sanitized examples rather than hand-written private
placeholder labels in public card examples.

## Output Details Are Hidden

Output details visibility is a generated-card display option.

Backend truth continues to own:

- selected lane
- output writes
- entity names
- manual override behavior
- isolation switches
- diagnostics
- runtime control

After changing this option, refresh or export the generated dashboard so the Manual
card has the latest YAML.

## Alert-Only Mode Looks Different

Alert-only mode intentionally changes what the generated UI should show. Control
surfaces and reason text should match the intentionally reduced control surface.

After toggling alert-only mode:

1. save options
2. let HI reload/regenerate
3. export or refresh cards if needed
4. update Manual card YAML

## What To Attach In A UI Issue

Attach or include:

- HI version
- Home Assistant version
- layout name if known
- what option or update happened before the issue
- native Home Assistant diagnostics
- sanitized screenshot if useful
- whether card YAML was refreshed/exported
- whether browser/app cache was cleared

Use sanitized screenshots and examples so private entity IDs, addresses, local paths,
device IDs, tokens, and personal telemetry stay private.

---

| Previous | Next |
| :-- | --: |
| [Air Quality and CO Safety](Air-Quality-and-CO-Safety) | [Release Validation for Users](Release-Validation-for-Users) |

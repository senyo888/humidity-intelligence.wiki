![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Generated Dashboards

Humidity Intelligence can generate Lovelace dashboard YAML so the UI reflects the same
runtime truth used by the backend. The dashboard works as a display surface for
configured telemetry, mappings, diagnostics, and reason text.

## Unpublished beta.6 candidate

Beta.6 retains backend-owned Stability collection and compact Outputs with native
controls in an on-demand window. Maintenance suggestions, neutral configured-rule
names and detail labels are clearer; the frontend does not reinterpret source rules.
This candidate is not a published Stable release or a HACS update.

Install the complete candidate package and restart Home Assistant. Refresh its
frontend resource, regenerate mobile/tablet exports and replace the corresponding
Manual-card content while preserving dashboard-owned styling and unrelated cards.
Restart resets in-memory Stability collection. No configuration migration is required.
See the [candidate output-monitoring guide](https://github.com/senyo888/humidity-intelligence/blob/senyo888-patch-1/docs/output-observation.md)
for the resource URL, native fallback and rollback instructions. The Stable preview
description and screenshots below describe earlier releases, not beta.6 UI evidence.

## v2.0.12 Update

v2.0.12 changes no generated-card bytes. Existing Manual cards need no re-export for
this update. The humanised Manual explanation comes from backend reason text.
After installing the package, fully restart Home Assistant and verify loaded identity
and registration using [HACS and Updates](HACS-and-Updates#v2012-update).

## Core Rule

Generated dashboards are designed to reflect backend truth.

In v2.0.8, default generated V2 dashboards are intentionally status/read-only surfaces
where appropriate. Pause/resume and standalone View Cards controls are kept out of
default runtime card surfaces; explicit Home Assistant service/admin workflows remain
available.

Dashboard content is grounded in backend and repository truth for:

- entities
- rooms
- zones
- services
- alert sources
- lane decisions
- output actions
- air-quality wording
- supported safety guidance

When a value is unknown, unavailable, optional, or outside the current configuration,
the generated UI can stay honest by hiding that surface or showing a safe degraded
state.

## When To Refresh Or Export

Refresh or export generated dashboards after changes such as:

- editing Humidity Intelligence options
- changing output detail visibility
- adding or removing configured telemetry
- changing zone, room, output, humidifier, or air-quality mappings
- installing or removing optional frontend cards
- updating Humidity Intelligence to a version with generated-card changes

The README, [Services Reference](Services-Reference), and repository service schema are
the practical path for the exact dashboard services available in the current release.

Generated card YAML is owned under `/config/humidity_intelligence/ui/`; registered
dashboard YAML remains under `/config/dashboards/<url_path>.yaml`. Single-entry card
exports keep unqualified default names, while multi-entry installations use
entry-qualified names. Adding or removing entries regenerates the current naming
shape, but superseded files can remain externally readable until an exact purge.
Always use the newest notification's exact path rather than inferring a filename.

The v2.0.10 generated cards keep ventilation and humidifier chips in one
horizontally scrollable Current Air Control row. Humidifier `On` and `Requested` use
cyan; `Idle`, `Retrying`, `Stopping`, and `Isolated` amber; `Fault` and `Degraded` red;
and `Unknown` grey. This is layout only: humidifier demand and observed output truth
remain independent from the selected ventilation lane.

Already-pasted Manual cards are static. After installing v2.0.10 and fully restarting
Home Assistant, run `refresh_ui`, export with
`dump_cards` or `view_cards`, replace the complete Manual-card YAML, and refresh the
frontend if cached. No registered or YAML-mode dashboard document should be replaced
with an HI card fragment.

`create_dashboard` is retained for call compatibility but is a no-write guidance
action. HI does not create, register, replace, or remove Home Assistant dashboards;
the supported workflow is the exported Manual-card YAML above.

For exact live `2.0.10-beta.7` visual examples captured after that full replacement
and refresh sequence, see [UI Gallery](UI-Gallery). The Wiki Gallery is browseable
documentation; canonical YAML and contribution review remain in the repository
`ui-gallery/` directory. The captures demonstrate package-and-card UI truth, not
soak or release approval.

## Optional Frontend Cards

Optional frontend cards can improve presentation, while the core Humidity Intelligence
runtime remains backend-owned.

When a frontend dependency is missing or Home Assistant exposes limited Lovelace
resource information, start with the dashboard/support path first. The backend control
engine has its own runtime evidence surfaces.

The default V2 control row uses a passive Stability preview badge instead of the old
Pause LIVE tile. The badge reads future diagnostics when present, degrades when absent,
while score calculation, lane selection, sensor creation, and output writes stay with
the backend/runtime paths.

## Common Symptoms

### The dashboard still looks old after an options change

Try:

1. Run the supported dashboard refresh/export flow from the current README.
2. Reload the dashboard in Home Assistant.
3. Clear browser/app cache if the old card layout is still visible.
4. Restart Home Assistant if the generated entities or card data still look stale.

For service examples, see [Services Reference](Services-Reference).

### A card is missing a chip or still shows a separate humidifier row

Check whether the source data is configured and available. Optional rows appear when
their required backend or diagnostics truth is present. A separate humidifier row is
also evidence that the pasted Manual card predates the beta.7 template; follow the
refresh, export, complete-replacement, and frontend-refresh sequence above.

### A card shows unavailable entities

Check the configured entities in Home Assistant first. The generated card shows truth
from the entities and mappings Home Assistant provides.

### Output details are hidden

Output details visibility is a generated-card display option. Runtime output behavior,
lane selection, manual override behavior, isolation switches, diagnostics, and entity
names stay owned by the backend.

## What To Attach In A UI Issue

Include:

- Humidity Intelligence version
- Home Assistant version
- generated layout name if known
- what changed before the issue appeared
- screenshot with private details removed
- native Home Assistant diagnostics download
- whether optional frontend cards are installed
- whether the dashboard was refreshed/exported after the change

Keep private entity IDs, local URLs, addresses, device IDs, tokens, and full personal
dashboards out of public issue text.

---

| Previous | Next |
| :-- | --: |
| [Diagnostics and Support Bundle](Diagnostics-and-Support-Bundle) | [UI Gallery](UI-Gallery) |

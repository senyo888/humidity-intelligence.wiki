![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Generated Dashboards

Humidity Intelligence can generate Lovelace dashboard YAML so the UI reflects the same
runtime truth used by the backend. The dashboard works as a display surface for
configured telemetry, mappings, diagnostics, and reason text.

<a id="hi-mcp-preview"></a>

## v2.3 cards

**Mobile and Tablet use revision 74.** Replace every saved layout at revision 73 or earlier, including v2.2.0 revision 66 and the revision 71 layouts from Beta 23, RC.1 and RC.2. You can keep the v2.2.0 standalone **HI Ventilation Guidance** card.

1. Back up Home Assistant, your package, settings and customised cards. [Install v2.3.0](HACS-and-Updates) on Home Assistant 2026.12.2 or newer and restart Home Assistant.
2. Once entities are available, run `humidity_intelligence.refresh_ui`. Re-export the layouts you use with `humidity_intelligence.view_cards` or `humidity_intelligence.dump_cards`.
3. Replace the entire Manual-card YAML for each affected layout. Reapply compatible customisations and update saved references to a renamed Output Status entity.
4. Check both revision indicators in Diagnostics. “UI current” confirms the revision. Check the displayed readings and actions separately.

[Upgrade and verification](https://github.com/senyo888/humidity-intelligence/blob/main/docs/releases/v2.3.0.md#upgrade-and-verification) · [Ask about a dashboard item](HI-MCP)

<a id="v22-rc1-cards"></a>

## v2.2 cards

Enable guidance for the centred logo in Mobile or Tablet and the standalone **HI Ventilation Guidance** export. Tap the standalone logo for the indoor target graph, or its body for the same detailed panel as the main cards. [Illustrated guide](Ventilation-Guidance)

V2.2.0 Mobile and Tablet use revision **66**. After installing the complete package and restarting Home Assistant, refresh the mappings, export every layout you use and replace the complete saved YAML on revision 65 or earlier. Replace an older standalone card with its fresh export. The final v2.2.0-rc.1 Mobile, Tablet and standalone exports remain compatible with v2.2.0.

## v2.1.2 Card Update

Both V2 layouts use revision **16**, with stamp schema/generator **1**.
From revisions 1–15, including v2.1.2-beta.1 revision 14, refresh/export and replace
every complete saved Manual-card YAML after installing the package and fully
restarting Home Assistant. Existing revision-16 cards remain compatible. See [the exact sequence](V2.1.2#update-and-verify).

The update footer recognizes Marketplace and legacy HACS. Its provider report,
the loaded integration version and the card revision are separate evidence.

<a id="v211-card-update"></a>

## Historical v2.1.1 Card Update

[v2.1.1](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.1),
published on 24 October 2026, uses V2 Mobile and Tablet revision **13**, superseding
revisions 1–12, with UI stamp schema/generator **1**. Existing beta.4 and RC.1
revision-13 cards remain compatible. Check the version HACS offers before updating.

**Earlier saved cards must be replaced; updating the package or refreshing the
browser does not update pasted YAML.** After installing the complete package and
fully restarting Home Assistant:

1. Run `humidity_intelligence.refresh_ui` to rebuild mappings and the rendered cache.
2. Use `humidity_intelligence.view_cards` for each required layout, or `dump_cards`
   for exports. `view_cards` posts the exact written path in a notification.
3. Open the new export under `/config/humidity_intelligence/ui/`.
4. Replace the **complete YAML** in each saved Mobile or Tablet Manual card and save.
   Include duplicate cards on other dashboards; each saved copy needs replacement.
5. Refresh the browser or Companion app. Clear its cache only if the old renderer
   remains, then check the card and its footer.

The final version bump alone does not require replacing compatible beta.4 or RC.1
revision-13 cards. Re-export is still needed after UI-affecting options or mappings
change. Pasting replacement YAML alone needs no Home Assistant restart; loading a new
package does. Restart/reload clears in-memory Stability history.

Single-level homes need no dummy second level. Humidity and temperature chips follow
saved Options: unconfigured levels are omitted, configured unavailable inputs stay
visible, and missing required mappings prevent a verified export.

<a id="v210-card-update"></a>

### Historical v2.1.0 card update

V2.1.0 used revision 9, superseding revisions 1–8, with stamp schema/generator 1.
Its RC.1 revision-9 cards stayed compatible with final v2.1.0. V1 Mobile needed fresh
YAML if it lacked that RC's Drift detail fix. Follow the guide for the version you install; these earlier sequences remain historical.

## Read the revision footer

| Status | Meaning |
| --- | --- |
| UI current | This card's declared revision matches the backend target for its layout. |
| UI update | The backend explicitly supersedes this revision; export and replace the card. |
| UI differs | Revisions differ without an established upgrade relationship; use the matching backend export. |
| UI unverified | Revision evidence is missing, unsupported, disconnected or cannot be associated with this card. |

The footer does not verify saved YAML bytes, custom edits, mappings, other clients or
release availability. See the [canonical revision contract](https://github.com/senyo888/humidity-intelligence/blob/main/docs/ui-revision-status.md).

V2 HI-owned details and expanded adaptive Outputs retain touch/keyboard opening,
manual dismissal and two-minute inactivity closing. V1 Drift remains an untimed
snapshot. Native Home Assistant more-info and the shared native Outputs expander
keep their own behavior.

<details>
<summary>Historical v2.0.12 card compatibility</summary>

## v2.0.12 Update

v2.0.12 changes no generated-card bytes. Existing Manual cards need no re-export for
this update. The humanised Manual explanation comes from backend reason text.
After installing the package, fully restart Home Assistant and verify loaded identity
and registration using [HACS and Updates](HACS-and-Updates#v2012-update).

</details>

## Core Rule

Generated dashboards are designed to reflect backend truth.

Default generated V2 dashboards are status/read-only surfaces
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

V2.1.1 generated cards keep ventilation and humidifier chips in one
horizontally scrollable Current Air Control row. Humidifier `On` and `Requested` use
cyan; `Idle`, `Retrying`, `Stopping`, and `Isolated` amber; `Fault` and `Degraded` red;
and `Unknown` grey. This is layout only: humidifier demand and observed output truth
remain independent from the selected ventilation lane.

Already-pasted Manual cards are static. Follow the
[v2.1.1 card update](#v211-card-update) above when upgrading older cards or changing
UI-affecting options, then refresh the frontend if cached. No registered or YAML-mode dashboard document should be replaced
with an HI card fragment.

`create_dashboard` is retained for call compatibility but is a no-write guidance
action. HI does not create, register, replace, or remove Home Assistant dashboards;
the supported workflow is the exported Manual-card YAML above.

Browse [UI Gallery](UI-Gallery) to choose a layout and see the card in use.
Canonical YAML and contribution review remain in the repository's `ui-gallery/`
directory.

## Optional Frontend Cards

Optional frontend cards can improve presentation, while the core Humidity Intelligence
runtime remains backend-owned.

When a frontend dependency is missing or Home Assistant exposes limited Lovelace
resource information, start with the dashboard/support path first. The backend control
engine has its own runtime evidence surfaces.

V2.1.1 uses backend schema 3/formula 4 and opens score details in a native dialog, with Diagnostics
more-info as the compatibility fallback. See [Stability Score](Stability-Score) for
deductions, collection, real history, gaps and reset behavior. Missing or malformed
payloads show no score; the card never derives a replacement value.

Hold Stability to switch between its normal display and **Disabled**. The badge
stays visible, and tap details, scoring and history continue. Home Assistant saves
the choice for your account and that HI entry across your sessions. Hold again to
restore it; other accounts and entries are unaffected.

Optional [output monitoring](Output-Monitoring) keeps native controls available in
its adaptive view. See that guide for resource setup, native fallback and rollback.

## Common Symptoms

### The dashboard still looks old after an options change

Try:

1. Run the supported dashboard refresh/export flow from the current README.
2. Reload the dashboard in Home Assistant.
3. Clear browser/app cache if the old card layout is still visible.
4. Restart Home Assistant if the generated entities or card data still look stale.

For service examples, see [Services Reference](Services-Reference).

### A card is missing a chip or still shows a separate humidifier row

Check configuration and mapping evidence first. V2 humidity and temperature chips
omit unconfigured levels but retain configured unavailable inputs. Other optional rows
follow their own backend or diagnostics evidence. A separate humidifier row is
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

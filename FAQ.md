![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# FAQ

## Do I need MCP to ask HI a question?

In [HI MCP v2.3.0](HI-MCP), signed-in Assist can use its own HI connection. A shared local device needs separate approval. The dashboard works without either. If a question gets a generic sensor answer, [check which tool the agent used](HI-MCP#check-a-reply).

## What is the Wiki for?

The Wiki is the public support manual.

Runtime behavior, entity semantics, generated dashboard logic, diagnostics, services,
release state, and migration requirements are defined by the repository source,
`README.md`, `docs/`, `manifest.json`, `hacs.json`, and release notes.

## How does Humidity Intelligence make control decisions?

Humidity Intelligence is deterministic. It resolves one explainable control decision
per evaluation cycle using configured Home Assistant telemetry, gates, profiles,
mappings, and priority rules.

## Why suggest opening a window when the humidity outside is higher?

Relative humidity depends on temperature. Cold outside air can show a higher percentage than a warm room and still carry less water vapour. HI estimates what the incoming air’s relative humidity would be at room temperature. For routine advice, it compares that estimate with the room’s humidity target and checks whether cold or heat is a reason to wait. Select the room and open **Outdoor moisture at indoor temperature** to see the comparison. [Ventilation Guidance](Ventilation-Guidance#indoor-target-graph)

## Why does the reason panel matter?

The reason panel shows why Humidity Intelligence selected the current runtime state.
It reflects backend truth and keeps dashboard language tied to the active decision.

If the reason panel and generated dashboard disagree with runtime behavior, report it
as a UI truth consistency issue.

## What role do generated dashboards play?

Generated dashboards are a supported display surface. Backend runtime behavior remains
owned by the integration, while optional frontend cards improve presentation where
available.

## Why is a chip or dashboard row missing?

For V2 humidity and temperature chips in v2.1.1, unconfigured levels are omitted;
configured sensors that become unavailable remain visible. A missing required mapping
prevents a verified export. Optional rows follow their own available source evidence.
Check [generated dashboard guidance](Generated-Dashboards) and diagnostics before
adding a placeholder sensor or second level.

## What does output detail visibility change?

Output detail visibility changes the generated-card display. Lane selection, output
writes, manual override behavior, isolation switches, diagnostics, and entity names
remain backend-owned.

## How should I handle carbon-monoxide safety?

Use certified carbon-monoxide alarms as the primary safety system.

Humidity Intelligence can reflect configured carbon monoxide telemetry and can use
configured carbon monoxide data in its emergency behavior where supported by the
current release. It acts as an additional Home Assistant awareness layer.

Install and maintain certified carbon monoxide alarms according to local regulations,
manufacturer guidance, and applicable safety requirements.

## Why do maintainers ask for diagnostics?

Diagnostics show the configured Home Assistant context: version, selected entities,
runtime state, gates, warnings, generated-card summary, and unavailable or unknown
configured entities. This is much faster and safer than guessing from screenshots.

## Which diagnostics file should I share?

Use native Home Assistant diagnostics for public GitHub issues unless a maintainer asks
for another file.

The `humidity_intelligence.dump_diagnostics` service is a fuller local debug export and
may contain more local context. Review it carefully before sharing.

## HACS still shows an old version. What should I check?

Compare the published version in GitHub Releases with the version HACS offers.
If HACS still shows an older release, refresh its repository information and check
again. A metadata refresh does not install HI. Once HACS offers the intended version,
follow the [upgrade steps](V2.1.2), then verify the loaded identity after a full restart.

## Where did `dump_cards` put my YAML?

Since v2.0.9, open `/config/humidity_intelligence/ui/` in File Editor. `dump_cards`
writes there without posting a completion path notification. Use `view_cards` when
you want the exact path in a persistent notification.

If you still see `/config/humidity_intelligence_cards_v2_mobile.yaml`, that is a
retained legacy root file and HI no longer refreshes it. Refresh File Editor and use
the file under `/config/humidity_intelligence/ui/`.

See [Troubleshooting Generated UI](Troubleshooting-Generated-UI) for multi-entry names,
missing-file checks, and safe manual cleanup of retained files.

## Can I use private entity names in an issue?

Public GitHub issues are public. If entity names reveal private rooms, people,
addresses, devices, or routines, sanitize them first.

Use examples like:

```text
sensor.example_room_humidity
switch.example_fan
binary_sensor.example_gate
```

## How do community comments or reactions affect features?

Comments and reactions are useful interest signals. Maintainer review and the
proposal/release process decide what gets implemented.

---

| Previous | Next |
| :-- | --: |
| [HACS and Updates](HACS-and-Updates) | [Configuration Walkthrough](Configuration-Walkthrough) |

![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Diagnostics and Support Bundle

See the [latest published release](https://github.com/senyo888/humidity-intelligence/releases/latest) for upgrade steps. In v2.2, the admin release check accepts v2.2.0-beta.1 through beta.6, v2.2.0-rc.1 and v2.2.0.

Humidity Intelligence is built to explain itself through Home Assistant entities,
reason text, generated dashboard state, and diagnostics. When something is confusing,
the diagnostics bundle gives maintainers the fastest clean view of what Home Assistant
and Humidity Intelligence can actually see.

## v2.1 Evidence

V2.1.2 retains backend-owned Stability and optional output-monitoring evidence,
native diagnostics schema `1` and its privacy boundary. The existing
`v205_release_check` name accepts the v2.1.0, v2.1.1 and v2.1.2 beta/rc/stable lines;
accepted version metadata alone does not prove a loaded installation.

On the live Diagnostics entity, Stability details include a dedicated unrecorded
payload for score history and a compact readable summary. Downloaded support
diagnostics remain sanitized; they are not a raw history archive. Review score
availability, deductions, rounding/ceilings and evidence separately from control
reason and observed output state. Missing evidence is not a healthy result.
Use [Stability Score](Stability-Score) and the
[output-monitoring guide](Output-Monitoring)
for interpretation. Restart/reload clears in-memory Stability history.

Stability uses schema 3/formula 4, separately from native diagnostics schema 1.
`count/303` measures progress toward the sample minimum, not guaranteed eligibility;
`count/432` is rolling coverage. Native Activity is not a telemetry panel. Detailed
local monitoring payloads can contain entity references; review or sanitize exports
before sharing. The preceding Stable release was
[v2.1.3](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.3), published 24 November 2026. See [upgrade and loaded-version guidance](V2.1.3).

## Download Diagnostics

In Home Assistant:

1. Open **Settings**.
2. Open **Devices & services**.
3. Open **Humidity Intelligence**.
4. Use the entry menu.
5. Select **Download diagnostics**.
6. Attach the downloaded file to your GitHub issue if you are comfortable sharing it.

Review the file before uploading. The diagnostics path is designed for support, but you
remain in control of what you share publicly.

## Why Maintainers Ask For It

The diagnostics bundle helps answer practical questions quickly:

- which Humidity Intelligence version is installed
- which Home Assistant version is running
- which feature areas are configured
- configuration and aggregate availability for telemetry, gates, zones, humidifiers,
  air quality, alerts and outputs, within the diagnostics redaction boundary
- whether configured entities are unavailable or unknown
- what runtime mode/lane is currently active
- what the reason text says
- what the current gate states are
- whether generated card data is present
- whether optional frontend dependency information is available
- whether diagnostics warnings are already pointing at the issue

That is usually better than asking for screenshots one at a time.

## Privacy Notes

Diagnostics are intended to be safer than a raw local export, but they are still your
Home Assistant data. Review the file before attaching it to a public issue.

The diagnostics flow is expected to redact sensitive values such as:

- tokens and bearer credentials
- secrets and passwords
- API keys
- webhook URLs
- URLs with query credentials
- location-like fields
- usernames, email, phone, host, IP, MAC, SSID, device ID, and unique ID fields

Since v2.0.10, native diagnostics report mapped runtime entity health as aggregate
availability counts. Mapping keys and mapped entity IDs are not retained, and
`dump_diagnostics` omits mapping keys as well. This closes a key-redaction gap found
during release forward validation; it does not change the runtime mapping itself.

`self_check` and release-validation reports can still include configured/generated
entity IDs needed to debug missing mappings. Treat those exports as local/private
until reviewed or sanitized. Native Home Assistant diagnostics and service exports
still need a quick privacy review before public sharing.

V2.1.2 retains native diagnostics schema `1`, the same redaction and aggregate
privacy boundaries, and the same Inspector compatibility. After a completed full
restart, use `custom_components.humidity_intelligence.version` and
`integration_manifest.version` as loader identity fields. HI's
`data.integration.integration_version` rereads the on-disk manifest and is only a
cross-check. Confirm the entry is loaded and entities/services are registered before
collecting runtime evidence. In v2.1.2, the historical `v205_release_check` service accepted the
v2.0.5-v2.0.12 plus v2.1.0, v2.1.1 and v2.1.2 beta/rc/stable versions; its name, admin gate, report path, runtime/device-
read-only scope, and physical-output limitation remain unchanged.

## HI Support Bundle Inspector

For supported files, open the optional
[HI Support Bundle Inspector](https://senyo888.github.io/humidity-intelligence/inspector/)
before attaching anything to an issue. The Inspector reads the file in your browser,
shows a reduced advisory summary and privacy-category warnings, and lets you copy a
bounded support handoff.

Selected diagnostic content is not uploaded, logged, analyzed remotely, or stored in
browser storage by the Inspector. It is still a preflight rather than an anonymity
guarantee: review both the file and the copied handoff before sharing.

`dump_diagnostics`, `self_check`, and `v205_release_check` write JSON under
`/config/humidity_intelligence/exports/`. The admin-only `self_check` action uses the
fixed path
`/config/humidity_intelligence/exports/humidity_intelligence_self_check.json`.
External report-writer actions require an authenticated admin user context;
contextless background automations/scripts are rejected.

Legacy config-root report files are retained during the v2.0.9 migration but are no
longer refreshed by HI. External tools can still read their stale content, so verify
a fresh owned-directory report before updating a consumer, then explicitly disable
the old root-path consumer.

## Native Diagnostics vs Local Export

Use native Home Assistant diagnostics for public GitHub support unless a maintainer
asks for something else.

The `humidity_intelligence.dump_diagnostics` service is a deeper local maintainer/debug
export. It can contain more local context than the native Home Assistant diagnostics
download, so review it carefully before sharing it publicly.

For service examples, see [Services Reference](Services-Reference).

## If Diagnostics Are Currently Unavailable

Open the issue anyway and include:

- Humidity Intelligence version
- Home Assistant version
- install path
- affected area
- what happened
- what you already tried
- sanitized logs or screenshots if helpful

Diagnostics help. A clear issue report is still useful while diagnostics are being
sorted out.

---

| Previous | Next |
| :-- | --: |
| [Getting Help](Getting-Help) | [Generated Dashboards](Generated-Dashboards) |

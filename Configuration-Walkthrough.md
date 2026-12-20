![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Configuration Walkthrough

This walkthrough is for a normal Home Assistant install where Humidity Intelligence is
already installed and you are setting it up through the integration UI.

## Add window and exterior-door advice in v2.2

To see whether opening a window or exterior door could help, give HI an outdoor reading to compare with each room.

1. During first setup, open **Sensors → Ventilation guidance**. If HI is already installed, open the integration’s **Settings → Sensors → Ventilation guidance**.
2. Select **Outdoor temperature** and **Outdoor relative humidity** from the same instrument. HI includes current and future rooms with indoor mappings by default. Select **This exposure represents outdoor air for the whole house** only if readings from that location represent the air entering the whole home. You can still use room guidance if you leave it unchecked.
3. Choose **Keep guidance settings**. On first setup you return to **Sensors**. Add your first indoor sensor if needed, then finish the wizard. On an existing installation you return to **Settings**, where **Save changes** applies your edits.
4. Refresh the HI mappings and export the V2 layouts you use. Replace each saved Mobile or Tablet Manual card with the complete new export. For a separate tile, add the **HI Ventilation Guidance** export as its own Manual card. [Export and install dashboard cards](Generated-Dashboards)

**Check the result.** Tap the centred logo to open **Indoor and outdoor air**. Select a room and check its temperature and humidity alongside the outdoor readings. If the panel says **Last reported**, expand **Calculation and sample evidence** to see which measurement HI is waiting for.

You can revisit **Advanced settings → Rooms to exclude**, combine rooms that share an air space, or add window and exterior-door contacts. These are optional. [Room comparisons, timing and opening contacts](Ventilation-Guidance#set-it-up)

## Version-specific labels

**[v2.1.2](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.2)** is
a previous Stable release, published on 8 November 2026. The labels below match its configuration flow.
Check the version offered in **Settings → Marketplace** on Home Assistant 2026.11
or later, or in HACS on earlier supported versions, before updating.

| Earlier label | Label in v2.1.2 |
| --- | --- |
| Frontend Dependencies | Dashboard add-ons |
| Global Gates | Operating schedule & limits |
| Telemetry Inputs / Telemetry Options | Sensors / Sensor settings |
| Temperature Slope | Temperature change settings |
| Thresholds & Comfort | Comfort and thresholds |
| Humidifiers (options menu) | Humidifier control |
| Air Quality (options menu) | Air quality control |
| Finish (final options action) | Save changes |

The configuration screenshots below come from earlier releases. Follow the v2.2
sequence below for a new installation. You can start with one room and return
to Settings later to add more.

## Before You Start

Have these ready:

- humidity sensors
- temperature sensors
- optional air-quality sensors
- optional presence, alarm, time, or manual gate entities
- optional fan, purifier, humidifier, ventilation, or alert-light outputs
- a rough idea of which rooms belong to each level or zone

Use stable, readable room labels. The labels are part of the explanation layer; they help the
reason panel, diagnostics, and generated dashboards stay understandable.

## Finding the Integration

Open **Settings -> Devices & services -> Humidity Intelligence**.

<img src="assets/configuration/ha-integration-entry-overview-v207.png" width="760" alt="Humidity Intelligence integration overview">

*Earlier layout; written guidance reflects current options.*

Use the integration entry to open the options workflow.

## The Setup Shape

On a first installation, v2.2 takes you through these pages in order.

1. **Welcome to Humidity Intelligence**
2. **Operating schedule & limits**
3. **Sensors**, where you can [set up Ventilation guidance](#add-window-and-exterior-door-advice-in-v22)
4. **Temperature change settings**, if you added temperature sensors
5. **Zones**, including optional level labels
6. **Humidifiers**
7. **Air Quality**
8. **Alerts and Emergencies**
9. **UI cards and dashboard add-ons**

On the final page you can check the optional add-ons and choose your dashboard
layouts. **V2 Tablet** is selected by default. V2 Mobile, the older V1 Mobile
layout and the View Cards Button are also available. To display an exported
layout, paste its complete YAML into a Home Assistant Manual card.

<img src="assets/configuration/options-menu-configuration-workflow.png" width="560" alt="Humidity Intelligence options menu">

*Earlier menu layout. Current settings include Output monitoring and Save changes.*

After setup, **Configure** opens **Settings** with these sections: Dashboard add-ons,
Sensors, Operating schedule & limits, Comfort and thresholds, Zones, Humidifier
control, Air quality control, Alerts, Temperature change settings, Output monitoring,
and Save changes. Section edits stay in the session until **Save changes**.

[HI MCP v2.3.0](HI-MCP) adds **Signed-in Assist answers**, **Read-only MCP answers**, **Household explanations** and **Room names in explanations**. All three routes start off. Naming a room does not enable access. Review each list separately because window advice and mould and condensation risk summaries can name several rooms together. Save your choices. For Assist, add **HI signed-in answers** to the selected agent and keep its other tools.

During initial setup, choose **Back to humidifiers** from Air Quality to revisit earlier steps. From Zones, return to **Temperature change settings** or directly to **Sensors** if no temperature sensors are selected. Check any humidifier or air quality settings left without a matching level before saving.

When first-run or options regeneration writes card YAML, HI posts the exact
`/config/humidity_intelligence/ui/...` paths in a notification. Multi-entry
installations use entry-qualified filenames. Open the notified file rather than
guessing a name, then copy its full YAML into the relevant Manual card.

If you are upgrading from the older config-root writer, do not reuse a retained file
such as `/config/humidity_intelligence_cards_v2_mobile.yaml`. HI no longer refreshes
that root file. Refresh File Editor after export and use only the new notified
`/config/humidity_intelligence/ui/...` path.

<a id="frontend-dependencies"></a>

## Dashboard add-ons

On first setup, the final **UI cards and dashboard add-ons** page shows which
optional Lovelace cards Home Assistant can see. After setup, you can check
again under **Settings → Dashboard add-ons**.

Optional frontend cards can improve presentation, while the backend control engine
continues to use its own runtime truth. When Home Assistant exposes limited Lovelace
resource information, treat that as a UI support signal first.

If frontend dependency detection is incomplete, continue setup and use generated dashboard
troubleshooting later. Optional cards must not block the backend control engine.

<a id="global-gates"></a>

## Operating schedule & limits

This page configures operating schedules, presence conditions and target profiles.
CO Emergency remains independent and highest priority; these settings are not a
promise that emergency ventilation stops outside ordinary operating conditions.

Common examples:

- time windows
- presence or alarm state
- manual pause
- outside action behavior
- target profile mode

Start with recommended defaults unless you already know the home needs a different
control window or target profile.

In v2.2 the built-in **Autumn** profile targets 50–60% relative humidity.
Above 60% the room is above target. At 68% it reaches the humidity-danger
threshold for all four built-in seasons. Automatic mode selects Autumn during
September–November. Choosing Autumn yourself uses the same band.

With **Custom**, HI calculates the danger threshold from your chosen band.
A custom band of 50–60%, for example, gives a danger threshold of **67.5%**.
Choose **Save changes** when you have finished editing an existing installation.

Important: gates are visible runtime truth. If a gate blocks control, the reason panel
and generated dashboard should say so.

<img src="assets/configuration/options-global-gates-essential.png" width="760" alt="Global gates essential options">

*Earlier layout; written guidance reflects current options.*

Advanced global-gate controls include the control-loop interval, startup UI mapping
refresh, generated-card output detail visibility, and custom humidity target bands.

<img src="assets/configuration/options-global-gates-advanced.png" width="760" alt="Global gates advanced tuning options">

*Earlier layout; written guidance reflects current options.*

<a id="telemetry-inputs"></a>

## Sensors

Telemetry is where HI learns what the home is doing.

For useful environmental control, configure humidity and temperature sensors for
active levels. Setup can save a small initial sensor set; missing evidence remains
explicit until configured inputs are available. Add air-quality telemetry only
where you have suitable Home Assistant entities.

For each sensor, keep these stable:

- entity
- type
- level
- friendly area name (the stored room label)

Assign every sensor to a level and room, even if you mostly care about whole-house
averages. That gives HI better context for diagnostics, generated cards, and alert
source explanation.

<img src="assets/configuration/setup-telemetry-inputs-empty.png" width="560" alt="Telemetry inputs before sensors are added">

*Earlier layout; written guidance reflects current options.*

When adding a telemetry sensor, choose the Home Assistant entity, sensor type, level, and
room label deliberately. Use labels that will still make sense in support reports and
generated dashboards.

<img src="assets/configuration/setup-add-telemetry-sensor.png" width="560" alt="Add telemetry sensor form">

*Earlier layout; written guidance reflects current options.*

<a id="thresholds-and-comfort"></a>

## Comfort and thresholds

This options page sets **Temperature comfort mode** and its custom temperature band.
Its advanced section also edits the two zones' saved trigger thresholds. Humidity
seasonal/custom profile selection and custom humidity bands are under **Operating
schedule & limits**. Keep seasonal profiles unless a deliberate custom band is needed.

<img src="assets/configuration/options-thresholds-comfort-essential.png" width="760" alt="Thresholds and comfort essential options">

*Earlier layout; written guidance reflects current options.*

Advanced threshold controls are for deliberate tuning after observing real behavior.
Custom comfort values and deterministic zone thresholds should stay explainable and
profile-relative.

<img src="assets/configuration/options-thresholds-comfort-advanced.png" width="760" alt="Thresholds and comfort advanced tuning options">

*Earlier layout; written guidance reflects current options.*

<a id="temperature-slope"></a>

## Temperature change settings

Temperature slope helps HI understand direction alongside the current reading.

In v2.3.0, **Back to sensors** keeps your last confirmed trend settings. When temperature sensors or their assignments change, review and confirm the trend pairings again. Check for unmatched sources after removing a sensor.

Most users should let HI calculate slope from configured temperature sensors. Use
provided slope sensors only when those entities are already stable and trusted in Home
Assistant.

The optional temperature chip row is a display choice. It shows backend comfort and
slope truth from HI rather than dashboard-side threshold guesses.

Advanced temperature-slope options let you decide whether HI calculates slope or uses
provided slope sensors. Source selection should use stable temperature entities only.
If an Advanced source list is collapsed and submits empty, HI falls back to the
configured temperature sensors or saved source defaults instead of trapping setup in a
hidden validation error.

<img src="assets/configuration/options-temperature-slope-advanced.png" width="760" alt="Temperature slope advanced options">

*Earlier layout; written guidance reflects current options.*

## Zones

Zones connect environmental problems to output behavior.

Before editing Zone 1 or Zone 2, the Zones step includes **Level display labels**.
Use this section only when you want friendlier names for the two level choices shown in
configuration, support output, and generated dashboard text.

These labels are display-only:

- Level 1 display label writes to `level_labels.level1`
- Level 2 display label writes to `level_labels.level2`
- empty labels fall back to `Level 1` and `Level 2`
- entity IDs, helpers, levels, zones, outputs, and runtime lanes keep their existing
  identities
- lane priority, zone ownership, output mapping, services, and backend control
  semantics stay backend-owned

Set labels before configuring individual zones so the Zone 1 / Zone 2 forms, trigger
labels, generated cards, diagnostics, and support text use the same wording. The
stored keys remain global even though the editor lives in the Zones workflow.
After setup, open **Options -> Zones -> Level display labels** to edit the same
display-only labels before changing Zone 1 or Zone 2.

After updating an existing install, review these labels if your household uses custom
floor or level names. Changing them updates display text after options are saved and
generated cards are refreshed; entity IDs and runtime behavior keep their existing
contracts.

A useful zone has:

- a readable label
- a level
- assigned rooms
- trigger context
- configured outputs
- normal and boost output stages where relevant

Boost should normally be stronger than the normal zone stage. Normal correction handles
routine imbalance. Boost is for higher-priority escalation such as condensation,
mould-risk, or humidity danger.

<img src="assets/configuration/options-zone-essential.png" width="760" alt="Zone essential options">

*Earlier layout; written guidance reflects current options.*

Advanced zone controls include normal and boost fan levels plus the Current Air Control
label used by generated cards. These labels are display truth only; they do not create
new lane decisions.

<img src="assets/configuration/options-zone-advanced.png" width="760" alt="Zone advanced tuning options">

*Earlier layout; written guidance reflects current options.*

## Humidifiers

Enable humidifier lanes only where you have real humidifier hardware.

Humidifier behavior is independent from the selected ventilation lane. That separation
is intentional and keeps ventilation and humidification from competing through hidden
dashboard logic.

<img src="assets/configuration/options-humidifier-lane-essential.png" width="760" alt="Humidifier lane essential options">

*Earlier layout; written guidance reflects current options.*

Advanced humidifier controls include lane removal and target-band adjustment. Use them
only when the humidifier should intentionally offset the active comfort band.

<img src="assets/configuration/options-humidifier-lane-advanced.png" width="760" alt="Humidifier lane advanced tuning options">

*Earlier layout; written guidance reflects current options.*

## Air Quality

Enable air quality only where you have suitable telemetry and outputs.

Supported AQ telemetry can include indoor air quality, PM2.5, VOC, CO2, and CO,
depending on what the current release and your configured Home Assistant entities
provide.

AQ is below emergency and moisture-risk lanes in the priority order. If a higher
priority issue is active, normal AQ response may wait.

<img src="assets/configuration/options-air-quality-lane-essential.png" width="760" alt="Air quality lane essential options">

*Earlier layout; written guidance reflects current options.*

Advanced AQ controls include lane removal, run duration, fan level, and trigger thresholds.
Keep AQ thresholds aligned with the sensor semantics you actually trust in Home Assistant.

<img src="assets/configuration/options-air-quality-lane-advanced.png" width="760" alt="Air quality lane advanced tuning options">

*Earlier layout; written guidance reflects current options.*

## Alerts

Alerts are derived from HI telemetry and risk logic. Humidity, mould, condensation,
and carbon-monoxide behavior stays tied to that explainable model.

Where an alert can be resolved to a room and zone, HI can use the configured zone boost
path. When the source mapping is incomplete, HI can explain the degraded state and keep
control on a safe path.

Visual indicator rules can map internal HI alert sources to optional target lights.
They are a notification surface, not a second control engine.

<img src="assets/configuration/options-visual-indicator-rule-essential.png" width="760" alt="Visual indicator rule essential options">

*Earlier layout; written guidance reflects current options.*

Advanced visual-indicator controls include thresholds, power entity selection, flash mode,
and flash duration.

<img src="assets/configuration/options-visual-indicator-rule-advanced.png" width="760" alt="Visual indicator rule advanced tuning options">

*Earlier layout; written guidance reflects current options.*

## Output monitoring and reusable meanings

Open **Configure -> Output monitoring -> Monitoring and dashboard view** to enable
optional monitoring and choose native or adaptive Outputs presentation. Use **Add a
monitoring rule** to select an output, source, meaning and exact rule. Numeric rules
use strict below/above comparisons: equality does not match and units are not
converted. HI does not infer a filter threshold from the source name.

A saved **Filter replacement** meaning is neutral. **Filter replacement suggested**
appears only when its rule matches. Faults stay explicit, and absent or unavailable
readings do not establish device health. For current details and resource setup, see
the [canonical output-monitoring guide](https://github.com/senyo888/humidity-intelligence/blob/main/docs/output-observation.md).

Monitoring starts disabled with native presentation. Adaptive presentation needs
the packaged `/humidity_intelligence/hi-adaptive-output-card.js` dashboard resource
registered as a JavaScript module, plus a fresh card export and complete YAML
replacement. Monitoring never commands devices or changes lane priority.

**Manage reusable meanings** opens the entry's **Reusable monitoring meanings**
library. Add a plain-text name, an existing classification and optional **What to do**
guidance; each source keeps its own exact detection rule. Names allow up to 80
characters, guidance up to 240 characters and the library up to 32 meanings. Rename,
reclassification and deletion show affected rules for review. An in-use meaning
needs an explicit replacement or removal of its rules. Missing definitions and
unavailable sources remain incomplete evidence, never clear monitoring.

**Import companion rules** is an explicit, previewed import from an eligible
companion bound to this HI entry. It does not modify or disable the companion and
does not import its pending historical observation custody. Validate any migration
before separately changing companion operation.

## Saving and cancelling

Sensor **Keep sensor changes** and rule confirmation stage edits only. Monitoring
**Keep changes and return** retains its draft in the main settings session. Only
**Save changes** persists the options. **Discard this visit's monitoring edits**
discards that visit's edits while preserving earlier staged settings.

On sensor Cancel confirmation, **Keep editing** returns to the originating form
with entered values retained. **Close without saving** discards the unsaved session.
Home Assistant's own close button bypasses this custom confirmation. Saving options
uses the existing integration reload, which resets in-memory history; it does not
restart Home Assistant.

**Return without changing** cancels a nested meaning editor. Leaving the monitoring
preview confirmation unchecked discards only that proposed change. Renamed entities
or changed registry identities need explicit review; a saved meaning cannot confer
another device's identity or rule.

Stability has no frontend score-setting form. It reads configured environmental
evidence and saved thresholds; the [Stability guide](Stability-Score) explains its
baseline, availability, rounding and caps. Neither a custom monitoring meaning nor
its guidance changes that calculation. To change only the badge display, hold the
Stability badge itself. The preference belongs to your signed-in account and HI
entry, rather than this settings form; tap details and backend collection continue.

See [Output Monitoring](Output-Monitoring) for resource setup, source recovery and
rollback with custom meanings.

## Stability Input Coverage

[Stability Score](Stability-Score) uses existing seasonal/custom targets, room/level
humidity, risk/drift telemetry and configured AQ conditions. Formula 4 uses individual
AQ measurements before composite IAQ. Missing hardware, unmapped conditions and
unavailable evidence remain distinct. Restart/reload requires a new baseline of at
least 303 valid samples plus the other evidence requirements; rolling coverage uses
432 ten-minute buckets. No V2 configuration migration is required.

## House Humidity Drift 7d

Create or verify the Home Assistant Statistics helper using the actual registered
HI House Average Humidity entity, a mean characteristic and seven-day max age.
The expected helper entity is `sensor.house_humidity_mean_7d`; do not create a
duplicate if it already exists. See the [helper setup details](Migration-Guide-V1-to-V2#house-humidity-drift-7d).
Allow real history to accumulate; unknown, unavailable and insufficient coverage
stay explicit in Diagnostics and Repairs.

## After Setup

After setup:

1. confirm the integration loads in **Settings -> Devices & services**
2. check the main HI entities
3. open the notified YAML export and add or replace a Manual card in your dashboard
4. refresh/export and replace the complete pasted YAML after relevant mapping or UI changes
5. download diagnostics if anything looks off

For UI-specific symptoms, see [Troubleshooting Generated UI](Troubleshooting-Generated-UI).

For support reports, see [Getting Help](Getting-Help).

The current flow is defined by repository
[config_flow.py](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/config_flow.py),
[monitoring options](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/adaptive_output/options.py)
and [form labels](https://github.com/senyo888/humidity-intelligence/blob/main/custom_components/humidity_intelligence/strings.json).
Those sources own behavior; this walkthrough is support guidance.

---

| Previous | Next |
| :-- | --: |
| [FAQ](FAQ) | [Understanding Control Decisions](Understanding-Control-Decisions) |

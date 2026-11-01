![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Why Environmental Stability Matters

Humidity Intelligence aims to keep a real home steady rather than chase one perfect
humidity number.

That matters because homes become uncomfortable through patterns: a bathroom that stays
wet too long, bedrooms that cool while moisture rises, an evening cooking spike that
lingers, or winter heating that slowly dries the air until the house feels sharp and
irritating.

This page explains the practical "why" behind environmental stability.

## The Short Version

Environmental instability usually shows up as:

- drift away from the active seasonal target
- imbalance between rooms
- humidity that stays elevated or low for too long
- recurring spread patterns after normal household routines
- risks that build before they become obvious

The dashboard number matters, but the pattern matters more.

## What Stability Score Adds

[Stability Score](Stability-Score) puts current readings alongside a rolling 72-hour
view of target adherence, steadiness, room balance, moisture risk, configured air
quality and recovery. It helps distinguish a brief fluctuation from recurring
imbalance, and an improving condition from one that has stayed consistently settled.

The useful part is the explanation: open the badge to inspect deductions, evidence
and recorded history. Missing observations stay visible, so the score can be read in
context rather than treated as a guarantee. Current alerts, device status and HI's
reason for controlling an output remain separate. This is included in
[v2.1.1](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.1.1), published
on 24 October 2026. Check the version offered in HACS before updating.

## Why Evenings And Nights Matter

Many homes load themselves with moisture just before people go to sleep.

Normal evening behaviour can include:

- cooking dinner
- boiling water
- running dishwashers
- showers and baths
- laundry drying indoors
- closing internal doors
- bedrooms cooling as outdoor temperature drops
- people adding moisture simply by breathing

One shower is normal. A whole family bathing one after another can push far more
moisture into the property. If that moisture then spreads through hallways and bedrooms
while surfaces cool, the house can feel unstable at exactly the point where people want
sleep conditions to settle.

That is one of the best use cases for Humidity Intelligence. It can see the rise,
compare it with the active seasonal profile, resolve the affected room or zone where
the configured mapping allows it, and act before the problem becomes condensation,
clammy bedding, stale air, or a poor night's sleep.

## High Humidity In A Real Home

High humidity is often felt before it is understood.

Rooms can feel close, sticky, or slow to settle. Bedding can feel warmer or slightly
clammy. Sleep can become lighter and more broken: turning the pillow over, waking up
sweaty, coughing in a damp bedroom, or opening a window during the night because the
air feels used up.

High humidity also makes it harder for the body to shed heat through evaporation. That
is why a room can feel uncomfortable even when the temperature reading looks ordinary.

## Condensation Means More Than Misted Glass

Condensation forms when moisture in warm indoor air meets a colder surface.

Common surfaces include:

- windows
- external walls
- cold corners
- uninsulated areas
- roof spaces
- hidden parts of the building fabric

At first, condensation may look like harmless mist on glass. Repeated over time, it can
become a building problem: peeling paint, stained plaster, swollen timber, musty
furniture, corrosion on fittings, damaged finishes, and dampness trapped where it is
hard to inspect.

Timber and other moisture-sensitive materials are especially vulnerable to repeated
wetting and slow drying. One damp evening matters less than the repeated cycle where
the home never quite dries out before the next moisture event begins.

## Mould, Dust Mites, And Health Comfort

Mould is more than an ugly patch in a corner. It is a sign that a surface has stayed
damp long enough for biology to take advantage.

Damp indoor environments are associated with respiratory symptoms, allergy irritation,
asthma worsening, coughing, wheezing, and irritation of the eyes, nose, throat, skin,
and lungs. Visible mould is only part of the concern. Dampness can also support
microorganisms and house dust mites, both of which can make a home feel harder to
breathe in for sensitive occupants.

Humidity Intelligence is an environmental control and visibility layer for Home
Assistant. Its job is to make the environmental pattern visible and, where configured
outputs allow it, support a steadier indoor condition.

## Why Duration Matters

A ten-minute bathroom spike is normal. A bathroom, hallway, and bedroom that remain
elevated for hours after evening showers is a different problem.

Duration is where a simple sensor reading becomes practical intelligence. If humidity
rises, remains high, and coincides with cooling surfaces, the home has more opportunity
to form condensation and support damp conditions. If the same pattern repeats every
night, it becomes a habit the building has to absorb.

HI models this by looking at runtime telemetry, target-relative state, room or zone
context, and deterministic priority. The useful question is whether the home is
returning to stability after a spike.

## Low Humidity Matters Too

Low humidity is quieter than dampness, but it can still make a home uncomfortable.

It often appears in colder seasons when heating warms the air while the moisture
content remains low. The result is the familiar winter feeling: dry throat in the
morning, irritated sinuses, dry cough, cracked lips, itchy skin, gritty eyes, contact
lenses becoming uncomfortable, or waking because the air feels sharp rather than fresh.

Prolonged dry air can make the body's normal moisture barriers work harder. Dry nose
and throat tissues can feel more irritated, coughs can become more persistent, skin can
lose comfort, and people with asthma or respiratory sensitivities may find the
environment less forgiving.

The home can feel it as well. Timber floors, furniture, doors, and other natural
materials can shrink, creak, crack, or move as they repeatedly dry out.

## Indoor Plants Are A Useful Clue

Indoor plants often show environmental instability before people think to check a
dashboard.

When humidity is too low, many houseplants transpire too quickly. They may show crispy
edges, brown tips, curling leaves, stalled growth, or new leaves that struggle to
unfurl cleanly.

When humidity is too high and air movement is poor, leaves and soil can stay damp for
too long, increasing fungal pressure and pest vulnerability.

Stable humidity means giving people, plants, furnishings, and the building fabric a
steadier background condition.

## How Humidity Intelligence Helps

Humidity Intelligence is useful because it treats the home as a changing environment
rather than a collection of disconnected readings.

It can:

- interpret humidity relative to the active seasonal profile
- identify whether the home is below target, in target, above target, or high risk
- resolve room and zone context where mappings are configured
- prioritise higher-risk moisture lanes above normal comfort response
- keep humidifier logic separate from ventilation lane resolution
- explain why a control decision happened
- degrade safely when inputs or mappings are missing

The result should feel calm rather than mysterious. The system watches the home drift,
acts through configured Home Assistant outputs where allowed, and explains what it is
trying to stabilise.

## Keep Dedicated Support For

Humidity Intelligence is an environmental control and visibility layer for Home
Assistant.

Use dedicated expertise, certified devices, and official guidance for:

- professional damp, mould, building, or ventilation assessment
- certified life-safety alarms
- medical advice
- local regulations
- proper building repair where water ingress or structural defects exist

If there is persistent damp, visible mould, water ingress, suspected structural damage,
or health concern, treat HI as useful telemetry and control support alongside proper
assessment.

## Further Reading

- [US EPA: A Brief Guide to Mold, Moisture and Your Home](https://www.epa.gov/mold/brief-guide-mold-moisture-and-your-home)
- [US EPA Mold Course: Chapter 2](https://www.epa.gov/mold/mold-course-chapter-2)
- [UK Government: Understanding and addressing the health risks of damp and mould in the home](https://www.gov.uk/government/publications/damp-and-mould-understanding-and-addressing-the-health-risks-for-rented-housing-providers/understanding-and-addressing-the-health-risks-of-damp-and-mould-in-the-home--2)
- [WHO: Indoor Air Quality Guidelines - Dampness and Mould](https://www.who.int/publications/i/item/9789289041683)
- [Cochrane: Dryness symptoms and indoor humidity evidence](https://www.cochrane.org/evidence/CD012219_interventions-preventing-or-reducing-dryness-symptoms-or-upper-respiratory-infections-educational)
- [RHS: Houseplant growing guide](https://www.rhs.org.uk/plants/types/houseplants/growing-guide)

---

| Previous | Next |
| :-- | --: |
| [Understanding Control Decisions](Understanding-Control-Decisions) | [Air Quality and CO Safety](Air-Quality-and-CO-Safety) |

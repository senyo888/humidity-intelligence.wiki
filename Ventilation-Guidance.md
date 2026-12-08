# Ventilation Guidance in v2.2

![Humidity Intelligence v2.2 Ventilation Guidance release illustration](assets/release_banner/v2.2_ventilation-guidance.jpg)

Would opening a bathroom window help after a shower? HI uses temperature and relative humidity from one outside instrument and compares them with the room’s own readings. It estimates how the incoming air would affect humidity at room temperature and checks the comfort targets before suggesting what to do. You can use guidance with automated air control, Manual or Alert-only. **Window and exterior-door contact sensors are optional.** Qualifying indoor and outdoor readings provide room advice on their own. A mapped contact makes that advice more specific. If a window or exterior door reports open, HI can follow humidity while it is open and name it in a closing suggestion when venting would move the room away from target.

## Read the logo

**On the HI Mobile or Tablet dashboard, tap the centred HI logo to open the Ventilation Guidance panel.** Look for **Indoor and outdoor air**. The panel opens at **Whole house**, where you can choose a room. **Press and hold the logo**, then release to pause window advice across the HI cards. Hold and release again to resume.

![Eight examples of the HI logo with the headline, detail, active target and explanation for each.](assets/ui-v2.2/logo-guide.png)

On Mobile and Tablet, enabling guidance replaces the familiar Current Air Control icon, title and status lines with the centred HI logo. The headline answers the immediate question. The next line names a room, opening or reason. Swipe longer lines to read them. The seasonal or custom target underneath gives the advice its reference point. The equipment chips, reason and their histories are still directly below.

| Logo colour | What it means |
| --- | --- |
| Gold | Opening a window could bring humidity closer to target. Check conditions at the opening. |
| Teal with a small window badge | **Window open** or **Exterior door open** means a mapped contact reports an opening in use. **Humidity improving** means the observed trend is on course to reach target. |
| Rust | Hold off on venting. The reason can be cold, heat or the moisture outdoors. If a contact reports an opening open, HI can name it and explain why you might close it. |
| Blue | All or most included rooms are on target. **No need to vent** appears when all rooms agree and the whole-house comparison qualifies. The second line can also point out a room with different needs. |
| Frosted grey | **No clear venting benefit** means the moisture comparison gives no clear reason to open a window. **Advice varies by room** means rooms disagree. **Limited room coverage** means some readings are missing and no response has a majority. Tap the logo for the details. |
| Red | An alert has priority. During a moisture alert the affected room can still get brief venting advice when current readings show it would help. In a CO emergency follow the CO alert. |
| Pink-purple | You paused advice. Hold the logo again to resume. An active alert keeps the logo red until it clears. |

A response shared by **more than half of the included rooms** can set the logo. A room waiting for readings still counts in the total. A combined room counts once. A named closing suggestion takes priority over the count. If eight of nine rooms have high humidity and are too cool to vent, expect **Cold limits venting** even if the ninth room is comfortable.

## Open the comparison

In **Whole house**, expand the headline to see one row per room. Select a room to compare venting, warming, cooling and waiting against its targets. A warming or cooling estimate assumes unchanged moisture and stays within the room’s temperature comfort limits before HI recommends it.

![Expanded Whole house view with eight of nine rooms ready, the indoor target graph and system effort.](assets/ui-v2.2/whole-house.png)

### Indoor target graph

![Example indoor target graph, with the indoor reading inside the illuminated target and the outdoor marker lower on the plot.](assets/ui-v2.2/indoor-target.png)

Read **relative humidity** across the graph and **temperature** up it. The filled dot represents the selected indoor reading. The centre ring lights up when that reading meets both targets. The amber ring marks the outdoor pair. The figures below give both measurements. Tap the graph for this view on its own. Close it to return to the same room.

Cold outdoor air can have a high relative humidity yet still carry less water vapour than a warm room. Open **Outdoor moisture at indoor temperature** to see the estimated humidity of the incoming air after it warms or cools. How far the room itself changes depends on how much air mixes.

<img src="assets/ui-v2.2/on-target.png" width="360" alt="The filled indoor dot lies inside the lit target ring. Above it, Whole house reports House coverage incomplete.">

**An average can be on target while house coverage is incomplete.** In this example, the indoor dot sits inside the lit ring. The measured house average is 20.4 °C and 56.2% humidity, within both active ranges. HI still needs confirmation that the outdoor sensor represents incoming air across the house before it can give a whole-house recommendation. You can still check individual rooms.

### Standalone HI Ventilation Guidance card

![Compact Ventilation Guidance card showing the house verdict, a room exception and both pairs of readings.](assets/ui-v2.2/standalone.png)

Use the standalone card on a dashboard where you want a quick check. Tap its **logo** for the whole-house indoor target graph. Tap **anywhere else on the card** for the full panel. On either full panel, **Graphs** opens the past 24 hours of house-average and outdoor temperature or humidity. Gaps show where readings are missing. **System effort** is optional and off by default on the standalone card. It distinguishes the time HI requested extraction from the time a mapped fan reported running, with coverage for each.

## Set it up

1. Open HI **Settings → Sensors → Ventilation guidance** and select temperature and humidity from the same outdoor instrument. Confirm whole-house coverage only when that exposure represents the house.
2. Your existing indoor rooms are included automatically. Use **Advanced settings → Rooms to exclude** for exceptions. You can combine rooms that share one air space and map their windows and exterior doors.
3. Choose **Keep guidance settings**, then **Save changes**. Refresh mappings and export each layout you use. Add the standalone export as a Manual card if you want a separate tile. [Generated dashboards](Generated-Dashboards)

HI checks four readings for each room. All four must be at most 15 minutes old and no more than ten minutes apart. It first looks for physical sample times, then verified reports, then actual changes in all four values. One comparison uses a single time source. A complete set that fails the timing check withholds that comparison.

<img src="assets/ui-v2.2/last-reported.png" width="350" alt="Grey outdoor ring labelled Last reported. The panel names the outdoor readings that need refreshing.">

A **Last reported** value is still useful to see. For the reason advice is waiting, open the room’s **Calculation and sample evidence**. Other rooms with enough evidence can still get their own advice. HI does not monitor outdoor particles or rain at the opening.

With optional contacts, HI uses the position Home Assistant reports. After a window opens, HI can watch for 30 minutes and suggest another closed window if progress is insufficient and fresh readings still favour venting. A trend on course to reach target in the next half hour holds that suggestion back. Opening and closing remain up to you.

[Full configuration, timing and contact rules](https://github.com/senyo888/humidity-intelligence/blob/v2.2.0/docs/ventilation-guidance.md) · [Understanding control decisions](Understanding-Control-Decisions) · [Stability Score](Stability-Score)

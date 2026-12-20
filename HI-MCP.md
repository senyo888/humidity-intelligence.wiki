![Humidity Intelligence Wiki](assets/hi-wiki-banner.png)

# Ask HI about your home

**[HI MCP · v2.3.0 Stable](https://github.com/senyo888/humidity-intelligence/releases/tag/v2.3.0)** requires Home Assistant 2026.12.2 or newer. [Install or update HI](HACS-and-Updates). All three connections are optional and start off.

**[Join the HI MCP discussion](https://github.com/senyo888/humidity-intelligence/discussions/181)** · What would you like to ask HI? Share a question in your own words and what made the answer useful or confusing. If HI missed a follow-up, include the question before it too. Use fictional examples in place of private details.

## Try a conversation in signed-in Assist

This example uses a room shared with Assist.

> **You** — Would opening a window in the study help?
>
> **HI** — I’d wait. Humidity is already in range.
>
> **You** — Can you explain that, please?
>
> **HI** — Incoming air could make the study too dry.

If you ask for clarification in the same conversation within two minutes, HI checks the latest readings for the same room. If you ask “Which ones?” after discussing just one room, HI will ask which rooms you mean. Ask about “the whole house” to broaden the question. A hold on automatic equipment control can coexist with window advice. Follow any warnings and check outdoor air quality and exposure to rain before opening a window.

## Choose which room names to share

In HI settings, open **Room names in explanations**. Each route starts with an empty list. Choose names separately for Assist, MCP and trusted local clients. Window advice and mould and condensation risk summaries can name several shared rooms together. The choice covers all authorised clients on that route, including future clients. Cloud providers may retain names. Visitors may hear replies from shared devices.

**To stop sharing room names**, clear the selections for that connection. If no selections are visible, use **Remove saved names missing from this list** or, when no names qualify, **Remove saved room names for this destination**. Choose **Save changes**. Leaving the list untouched can allow saved names to return when guidance resumes. Earlier replies can still contain names. [Room sharing and removal](https://github.com/senyo888/humidity-intelligence/blob/main/docs/assist-answers.md#room-names-in-explanations)

## Choose one connection

The three routes are independent and off by default. None of the six explanation tools operates equipment. Other tools connected to your assistant may have different permissions.

### Signed-in Assist

1. In HI options, open **Signed-in Assist answers**. Select the intended conversation agent, verify its identity and save.
2. Add **HI signed-in answers** in that agent’s settings. Keep its other tools. Selecting **Humidity Intelligence** alone in Assist gives general dashboard help.
3. Use the pipeline assigned to that agent and start a fresh conversation. You can ask in everyday English. A cloud provider may process or retain your conversation. HI checks the signed-in user’s access when a current answer needs restricted sources.

### Authenticated MCP client

Use Home Assistant’s Model Context Protocol server with the resident’s own identity and permissions. Never retry a denial as another user or route a shared device through an administrator account. Review its current API selection, read-only setting and administrator restriction. In HI options select **Read-only MCP answers**, then **Enable read-only HI answers**. For a dedicated read-only server, select **Humidity Intelligence** alone. If the server exposes all tools, mixes APIs or permits actions, review and enable **Allow HI on a shared or action-capable MCP Server** only if that scope is intended. Keep all existing selections and restrictions. For an explicit list, add **Humidity Intelligence** alongside the other APIs. A server exposing all tools needs no selection edit. Refresh discovery and confirm that your previous tools remain available.

### Shared household device

An administrator enables **Share household explanations** in **Household explanations**. Connect a trusted local adapter, match the full certificate fingerprint independently, then approve the intended device and save. The adapter is separate from the HI package. Keep all questions and answers local. Reconnect and approve the intended connection again after a restart, reload or certificate change. Anyone nearby, including a visitor, may hear the six answers without a personal login. Choose room names separately for each route. A shared device gains no configuration authority.

### Follow-ups outside Assist

MCP and shared clients must send the full question each time. Unless the client supplies the context, repeat the room and subject, such as “Would airing the study help?”

## Six questions to try

| Ask | What to check |
| --- | --- |
| Should I open the windows? | [Ventilation Guidance](Ventilation-Guidance), the current hold, and whether some readings are missing. |
| Is HI controlling the fans? | [Control decisions](Understanding-Control-Decisions). A fan reporting on cannot prove who started it or that air is moving. |
| Has my score changed? | [Stability Score](Stability-Score). A restart starts collection again. |
| Do we need more humidity? | Humidifier demand, a command attempt and reported operation are separate. |
| Are the outputs reporting? | [Output Monitoring](Output-Monitoring). A report alone cannot prove equipment health. |
| What happens if I hold the logo? | [Dashboard gestures](Generated-Dashboards). A definition works even with missing readings. |

## When a device needs attention

Ask “Do any HI outputs need my attention?” With Output Status access, Assist and authenticated MCP can report filter, refill, cleaning and low battery notices. One device can have several notices. Shared devices give broader categories. Open **Outputs** to identify the devices. A diagnostic source needing review means monitoring needs attention. A clear report cannot confirm physical operation.

In signed-in Assist, follow up with “Please explain” in the same conversation within two minutes. HI checks current evidence and access again. An agent can rephrase an answer when HI allows it. Warnings and limitations must travel with the advice.

## Check a reply

- **Air quality or window advice** — HI can select an air quality response while humidity is in range. Ask what triggered air control, then ask whether airing would help. A humidity comparison cannot establish outdoor air safety.
- **Card version** — Read the footer on the displayed card. A client can explain what the indicator means without seeing your screen.

- **Wrong subject** — Start a new conversation and repeat the question. Check that Assist called an HI tool. A list of MCP tools only proves discovery on that client.
- **Permission denied** — Check the account or approved connection. HI must withhold restricted information.
- **Stale or unavailable** — Check the relevant reading and timestamp on the dashboard. Changing permissions cannot refresh a sensor.
- **Partial answer** — Only part of the area may have reported. Separately, a room can count towards a total while its name remains private.

For a repeatable problem, [report the steps](Getting-Help) using fictional room names, the route, versions, expected result and what you heard. Leave out private readings, conversation logs, tokens and device identifiers.

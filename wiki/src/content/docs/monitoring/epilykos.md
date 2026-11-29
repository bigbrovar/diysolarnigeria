---
title: "Recommended: Epilykos"
description: Epilykos is a free, open source, self-hosted monitoring dashboard. What it does, what it supports and how to install it, from its own documentation.
contributors: [bigbrovar]
discussed: November 2026
sidebar:
  order: 2
  label: Epilykos (recommended)
---

*bigbrovar's recommendation, with the details taken from the Epilykos documentation. Checked in November 2026.*

**Which monitoring dashboard does bigbrovar recommend?**

[Epilykos](https://epilykos.ashipaek0.com.ng/). It is a dashboard for solar systems, batteries and smart homes that runs on your own hardware and keeps your data in your house. It is an open source project by AshipaEk0.

It is free and open source, under the GPL version 3 licence.

## Why this one

- **bigbrovar's view:** what he likes most is the architecture. In his words the service is well built, with very good security.
- **It covers equipment common in Nigeria.** The supported list includes Growatt and Felicity dongles and Voltronic type inverters.
- **Your data stays local.** There is no outside server between you and your inverter.
- **It is open source.** The code is public, so anyone can inspect it.

*Everything below this line is from the Epilykos documentation, not from group posts.*

## What it connects to

| Type | Examples |
|---|---|
| Inverter Wi-Fi dongles | Solarman V5, LuxPower, Growatt, Felicity |
| Modbus | Over RS-485 or the network |
| RS232 inverters | Voltronic, Victron VE.Direct, SolaX, Phocos |
| Battery BMS | Over Bluetooth or a cable |
| Other sources | Home Assistant, MQTT, Tuya devices, any web service that returns JSON |

Check the [supported hardware page](https://epilykos.ashipaek0.com.ng/data-sources/supported-hardware) for your exact model.

Several lithium packs can be added and combined so they show as one battery bank.

## What you get

- Dashboards you can edit, with a ready-made default in light and dark mode so you do not start from a blank page
- Live readings, history and charts
- Alerts by push notification, Telegram and other channels
- Solar forecasts and savings tracking
- Remote access through Tailscale or a Cloudflare Tunnel
- Device setting controls, with safety checks
- Encrypted backups

## How to install it

| Option | Best for | Guide |
|---|---|---|
| EpilykosOS on a Raspberry Pi | Most people. Flash a memory card and finish setup in the browser. | [Install on a Raspberry Pi](https://epilykos.ashipaek0.com.ng/getting-started/install-epilykos-os) |
| Docker | Anyone who already runs a home server, mini PC or NAS | [Install with Docker](https://epilykos.ashipaek0.com.ng/getting-started/install-docker) |
| Windows installer (beta) | A Windows PC that stays on | [Install on Windows](https://epilykos.ashipaek0.com.ng/getting-started/install-windows) |

You still need a way to connect to your inverter or battery. That depends on the ports your equipment has, so start with its manual.

There are video walkthroughs in the [Epilykos playlist on YouTube](https://youtube.com/playlist?list=PLJC5map7t7-Q).

## If your inverter is not supported

Epilykos reads each inverter from a profile file, and you can add your own. Its documentation has a guide: [Add your inverter](https://epilykos.ashipaek0.com.ng/development/add-your-inverter).

## Links

- Documentation: [epilykos.ashipaek0.com.ng](https://epilykos.ashipaek0.com.ng/)
- Source code: [github.com/ashipaek0/Epilykos](https://github.com/ashipaek0/Epilykos)

:::note
Epilykos changes quickly. The features and supported hardware listed here were checked against its documentation in November 2026. Its own site is the up to date source.
:::

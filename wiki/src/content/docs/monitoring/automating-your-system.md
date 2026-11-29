---
title: Automating your system
description: Automations that members actually run, from a timer on a freezer to forecast-based grid charging, and the hardware they use to do it.
contributors: [bigbrovar, Niyi Solar, Net NL, AshipaEk0, LifeofDan-EL, Sanusi]
discussed: April 2024, May 2024, September 2024, November 2024, June 2025, September 2025, March 2026
sidebar:
  order: 3
---

*From posts by bigbrovar, Niyi Solar, Net NL, AshipaEk0, LifeofDan-EL and Sanusi in the DIY Solar Nigeria group (April 2024 to March 2026) and by bigbrovar on Nairaland (September 2025).*

**What is worth automating, and what do I need to do it?**

Automation does not replace a well sized system. bigbrovar's view is that it is always useful for getting more out of a system, however large the system is. Start with the simple ones.

## Level 1: timers

The simplest automation is a timer, and it is the one with the biggest effect on a small system.

bigbrovar's advice for a small battery: put the fridge or freezer on a cheap smart plug, timed to run from about 8 am to 4 pm. It runs from the panels during the day and stays off the battery at night. The same idea suits a pump or a water heater. See [Pumps, fridges, heaters and other heavy loads](/wiki/appliances/pumps-fridges-heaters-and-heavy-loads/).

Sanusi's water system shows the oldest automation of all. Float switches in the overhead tanks start and stop the borehole pumps by water level, with no electronics involved.

## Level 2: switch loads by battery level

A timer does not know whether the sun is out. The next step is to switch a load according to the battery's state of charge.

Niyi Solar's rules for a 3,000 W water heater:

| Rule | Setting |
|---|---|
| Switch on | Battery at 95% |
| Switch off | Battery down to 92% |
| Only if the house load is below | 6,500 W |
| Switch off if the house load reaches | 7,000 W |
| Once on, run for at least | 45 minutes |

Three ideas in those rules carry over to any load:

- **A gap between on and off.** Without one, the load switches on and off every few seconds as the reading hovers around a single figure.
- **A check on total load,** so the automation never overloads the inverter.
- **A minimum run time,** so passing clouds do not cause constant switching.

## Level 3: manage the battery

bigbrovar's own system slows its charging as the battery fills. An automation reduces the charge current from 160 A down to 30 A at 98%, on a 560 Ah bank. The slow finish gives the balancer time to work, and no cell jumps to the limit. See [Top balancing lithium cells](/wiki/lithium-batteries/top-balancing/).

This needs a system where the battery, the inverter and the charge controllers all report to one controller.

## Level 4: use the weather forecast

On bigbrovar's current system, an automation reads a solar forecast, predicts the next day's yield, and decides whether to allow charging from the grid and how much. The grid is used only when a poor day is coming. See [Getting through the rainy season](/wiki/plan-your-system/getting-through-the-rainy-season/).

## Keep records

Automation is also for counting things you could not count by hand:

- **Hours of grid supply.** AshipaEk0 tracks how long the grid was on each day, week, month and year, and how much energy he took from it.
- **Daily peaks.** LifeofDan-EL records each day's highest solar output and highest load, with the time each happened.

Figures like these tell you whether the system is sized right, and they are the evidence when you decide on an upgrade.

## What bigbrovar asks of the setup

His requirements for the computer that runs it all:

- It just works, and keeps working without attention.
- It stores data when the internet is down and uploads when the connection returns.
- It ties the solar data into the rest of the house.
- It allows remote control, not only viewing.

For the software and hardware that collect the data, see [How to monitor your inverter and battery](/wiki/monitoring/how-to-monitor-your-system/).

## Hardware notes from members

**Switching a water heater.** For a member planning to use the Shelly Plus 1PM, which switches a load and measures its power, bigbrovar's advice was to buy the fourth generation, which is more stable and has an overheat alarm. That alarm matters on a high current heating load such as a water heater.

**Zigbee devices.** Net NL's primer:

- You need a coordinator, which is the device people loosely call a hub. A coordinator on the network cable gives you more freedom over where to place it than a USB one.
- For software there are two common choices. He prefers Zigbee2MQTT, which he finds has the larger community, and its website lists the devices it supports.
- Zigbee is a mesh. Mains-powered devices act as routers and extend the network. Battery devices do not, but their batteries last a year or more.

**Controlling an air conditioner.** An infrared blaster lets an automation operate an air conditioner as its remote would. Net NL's experience across five of them:

- Choose one that works over your own network. His Broadlink units are set up once in their app and then run locally.
- A very cheap Wi-Fi unit he owns works only through its maker's cloud. With no internet, it does nothing.
- Zigbee blasters exist in mains-powered and battery-powered forms. The battery ones are easier to place.

## Two cautions

- **Check the switch's rating against the load.** A small smart plug is not built to switch a water heater or a pump. For heavy loads, use a device rated for the current, or have the smart device operate a contactor that does the switching.
- **Prefer devices that work without the internet.** An automation that protects your battery should not stop because the connection is down.

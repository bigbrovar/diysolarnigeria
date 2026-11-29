---
title: Pumps, fridges, heaters and other heavy loads
description: Why motors and compressors need a bigger inverter than their label suggests, what kVA means, and how to run pumps, fridges and water heaters from surplus solar.
contributors: [Gbenro, AshipaEk0, Net NL, bigbrovar, Niyi Solar, Sanusi, LifeofDan-EL]
discussed: May 2023, March 2024, May 2024, June 2024, August 2024, October 2024, January 2026
sidebar:
  order: 2
---

*From posts by Gbenro, AshipaEk0, Net NL, bigbrovar, Niyi Solar, Sanusi and LifeofDan-EL in the DIY Solar Nigeria group (May 2023 to January 2026).*

**Why does a small pump or freezer trip an inverter that should carry it easily, and how do I run heavy appliances well?**

## Two numbers for every appliance

Gbenro's starting point: an inverter has to meet two needs.

- **Typical power.** What the appliance draws once it is running. The inverter's continuous rating has to cover the total of these.
- **Surge power.** What it draws for the first few seconds. Appliances with electric motors need far more to start than to run.

The common surge loads are pumps, compressors, air conditioners, fridges and freezers.

AshipaEk0 gives a way to recognise them without a meter. They are the appliances that make the lights dip when they come on, whether you are on the grid or a generator. On the label, their current in amps is higher than for other appliances.

Choose an inverter whose rating covers the surge, not only the running total. An inverter that is repeatedly pushed past its limit at start-up wears out early.

## Why inverters are rated in kVA

Net NL's explanation of a figure that confuses many buyers:

- **Real power, in kW,** does useful work. Heaters, TVs and light bulbs use almost nothing else.
- **Reactive power** is borrowed to create magnetic fields. Anything with a motor or a coil needs it: air conditioners, fridges, pumps.
- **Apparent power, in kVA,** is the two combined, and it is what the inverter has to supply on its AC side.

So a house full of motors gets fewer useful kilowatts out of an inverter than a house full of heaters and electronics. Makers quote kVA because they cannot know what your appliances will do with the current.

Gbenro's formula for turning a load into an inverter size uses a power factor of 0.8:

**kVA = watts ÷ (1,000 × 0.8)**

A 4,000 W total needs a 5 kVA inverter by that sum. Use the surge-inclusive total for motor loads.

## Pumps

- **Large pumps want a transformer-based inverter.** AshipaEk0 puts the line at about 2 hp for submersible pumps, and includes surface pumps with them. See [Low frequency or high frequency inverter?](/wiki/inverters/low-frequency-or-high-frequency/)
- **A pump raises your peak, not your average.** bigbrovar's house at the time averaged under 1.5 kW, and rose to about 2.5 kW only when the pump and an air conditioner ran together. Size the inverter for that moment.
- **Pump in daylight.** bigbrovar lists the water pump among the loads to run at midday, when the panels can carry it and the battery is not involved.
- **Float switches keep it simple.** Sanusi uses float switches in his overhead tanks so the borehole pumps start and stop by water level, with nobody watching.
- **A separate inverter is an option on big sites.** Sanusi runs one inverter for the house and a second for everything outdoors: borehole, pressure and irrigation pumps and the heater.

## Fridges and freezers

- **Count the hours, not the label.** A freezer does not run all the time. In bigbrovar's own audit a 150 W freezer was counted for 6 hours a day, which is 900 Wh.
- **Run them from the sun.** His advice for a small battery: put the fridge or freezer on a cheap smart plug, timed for about 8 am to 4 pm. It then runs from the panels and stays off the battery at night.
- **Old ones are the hard ones.** AshipaEk0 lists old freezers among the loads that need a transformer-based inverter because of their start-up surge.

## Water heaters

A water heater is a simple load with no surge, but a large one. The best place for it is the surplus your panels produce after the battery is full.

Niyi Solar's own setup shows the logic, for a 3,000 W central water heater on a second inverter output:

| Rule | Setting |
|---|---|
| Switch the heater on | When the battery reaches 95% |
| Switch it off | When the battery falls to 92% |
| Only if the house load is below | 6,500 W |
| Switch it off if the house load reaches | 7,000 W |
| Once on, run for at least | 45 minutes |

The heater only ever uses solar that would otherwise go to waste. It can never run the battery down or overload the inverter, and the minimum run time stops it switching on and off as clouds pass.

His inverter does this itself, through its own control settings. On other systems the same idea needs a timer or an automation.

## Use heavy loads to protect the battery

bigbrovar turns the problem around. Loads take priority over battery charging, so a heavy load running at midday takes current that would otherwise be pushed into the battery. On a system with more panel than the battery can safely absorb, a pump, water heater, freezer or air conditioner running in the middle of the day keeps the charge current at a safe level.

The system has to be planned that way. Too much load and the battery is starved. Too little and it is flooded.

See [Sizing panels to a charge controller](/wiki/panels/sizing-panels-to-a-charge-controller/) and [Charging tubular batteries](/wiki/tubular-batteries/charging-tubular-batteries/).

## Small loads add up too

The cheapest energy is what you do not use. bigbrovar's night-time loads when he ran on tubular batteries show what efficient appliances can do:

| Appliance | Power |
|---|---|
| 43 inch LED TV, medium brightness | 20 W |
| DC ceiling fan | 15 W each |
| Small DC standing fan | 10 W |

The whole house ran on about 90 W at night. For comparison, another member's audit lists ordinary ceiling fans at 50 W each.

For air conditioners, see [Air conditioners on solar](/wiki/appliances/air-conditioners-on-solar/).

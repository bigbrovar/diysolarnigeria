---
title: Pumps, fridges, heaters and other heavy loads
description: Why motors and compressors need a bigger inverter than their label suggests, what kVA means, and how to run pumps, fridges and water heaters from surplus solar.
contributors: [Gbenro, AshipaEk0, Net NL, bigbrovar, Niyi Solar, Sanusi, LifeofDan-EL]
discussed: May 2023, March 2024, May 2024, June 2024, August 2024, October 2024, January 2026
sidebar:
  order: 2
---

*Distilled from posts by Gbenro, AshipaEk0, Net NL, bigbrovar, Niyi Solar, Sanusi and LifeofDan-EL in the DIY Solar Nigeria group (May 2023 to January 2026). Who contributed what is listed at the end.*

**Why does a small pump or freezer trip an inverter that should carry it easily, and how do I run heavy appliances well?**

## Every appliance has two power figures

- **Running power** is what the appliance draws once it is going. Your inverter's continuous rating has to cover the total of these.
- **Surge power** is what it draws for the first few seconds. Anything with an electric motor needs far more power to start than to run.

The common surge loads are pumps, compressors, air conditioners, fridges and freezers.

You can recognise them without a meter. They are the appliances that make the lights dip when they come on, whether you are on the grid or a generator. On the label, their current in amps is higher than for other appliances.

Choose an inverter whose rating covers the surge, not only the running total. An inverter that is pushed past its limit at every start wears out early.

## Why inverters are rated in kVA

Power on the AC side comes in two kinds:

- **Real power, in kW,** does useful work. Heaters, TVs and light bulbs use almost nothing else.
- **Reactive power** is borrowed to create magnetic fields. Anything with a motor or a coil needs it: air conditioners, fridges, pumps.

The two together are the **apparent power, in kVA**, and that is what the inverter has to supply. So a house full of motors gets fewer useful kilowatts from an inverter than a house full of heaters and electronics. Makers quote kVA because they cannot know what your appliances will do with the current.

To turn a load into an inverter size, allow for a power factor of 0.8:

**kVA = watts ÷ (1,000 × 0.8)**

A total of 4,000 W needs a 5 kVA inverter. For motor loads, use the total that includes their surge.

## Pumps

- **Large pumps need a transformer-based inverter.** That means surface pumps, and submersible pumps of about 2 hp and above. See [Low frequency or high frequency inverter?](/wiki/inverters/low-frequency-or-high-frequency/)
- **A pump raises your peak, not your average.** One contributor's house averaged under 1.5 kW and rose to about 2.5 kW only when the pump and an air conditioner ran together. Size the inverter for that moment.
- **Pump in daylight.** Run the pump at midday, when the panels can carry it and the battery is not involved.
- **Fit float switches.** With a float switch in the overhead tank, the pump starts and stops by water level and nobody has to watch it.
- **On a big site, consider a separate inverter.** One contributor runs one inverter for the house and a second for everything outdoors: borehole, pressure and irrigation pumps and the heater.

## Fridges and freezers

- **Count the hours, not the label.** A freezer does not run all the time. In one contributor's audit, a 150 W freezer was counted for 6 hours a day, which is 900 Wh.
- **Run them from the sun.** With a small battery, put the fridge or freezer on a cheap smart plug timed for about 8 am to 4 pm. It then runs from the panels and stays off the battery at night.
- **Old ones are the hard ones.** An old freezer has a heavy start-up surge and belongs on a transformer-based inverter.

## Water heaters

A water heater has no surge, but it is a large load. The best place for it is the surplus your panels produce once the battery is full.

These rules, from a contributor's own system with a 3,000 W central water heater, show how:

| Rule | Setting |
|---|---|
| Switch the heater on | When the battery reaches 95% |
| Switch it off | When the battery falls to 92% |
| Only if the house load is below | 6,500 W |
| Switch it off if the house load reaches | 7,000 W |
| Once on, run for at least | 45 minutes |

Set up this way, the heater only uses solar that would otherwise go to waste. It cannot run the battery down or overload the inverter, and the minimum run time stops it switching on and off as clouds pass.

That inverter does this through its own control settings. On other systems the same idea needs a timer or an automation.

## Use heavy loads to protect the battery

Loads take priority over battery charging. A heavy load running at midday takes current that would otherwise be pushed into the battery.

So on a system with more panel than the battery can safely absorb, running a pump, water heater, freezer or air conditioner in the middle of the day keeps the charge current at a safe level.

The system has to be planned that way. Too much load and the battery is starved. Too little and it is flooded.

See [Sizing panels to a charge controller](/wiki/panels/sizing-panels-to-a-charge-controller/) and [Charging tubular batteries](/wiki/tubular-batteries/charging-tubular-batteries/).

## Small loads add up too

The cheapest energy is what you do not use. These are the night-time loads of one contributor's house in its tubular battery years:

| Appliance | Power |
|---|---|
| 43 inch LED TV, medium brightness | 20 W |
| DC ceiling fan | 15 W each |
| Small DC standing fan | 10 W |

The whole house ran on about 90 W at night. For comparison, an ordinary ceiling fan is about 50 W.

For air conditioners, see [Air conditioners on solar](/wiki/appliances/air-conditioners-on-solar/).

## Who contributed what

| Part | From |
|---|---|
| Running and surge power, and the kVA formula | Gbenro |
| Recognising a surge load, and which loads need a transformer-based inverter | AshipaEk0 |
| Real, reactive and apparent power | Net NL |
| Peak load, daylight pumping, fridge timing, heavy loads protecting the battery, the 90 W night | bigbrovar |
| Water heater rules | Niyi Solar |
| Float switches and a separate inverter for outdoor loads | Sanusi |
| Ceiling fan comparison | LifeofDan-EL |

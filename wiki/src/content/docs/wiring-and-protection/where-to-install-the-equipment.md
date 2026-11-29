---
title: Where to install the inverter and battery
description: How heat, dust and poor ventilation shorten the life of inverters and batteries, and how to choose and check a location.
contributors: [bigbrovar, Niyi Solar]
discussed: May 2023, May 2024, July 2024, August 2024, September 2024, November 2024
sidebar:
  order: 6
---

*From posts by bigbrovar and Niyi Solar in the DIY Solar Nigeria group (May 2023 to November 2024), with published sources where marked.*

**Does it matter where the inverter and battery go?**

Yes. Heat and dust decide how long the equipment lasts and how much of its rated power you actually get.

## Heat reduces what an inverter can deliver

An inverter's rating is given at a cool temperature. As it heats up, the power it can sustain falls.

Niyi Solar's example is a 5 kVA transformer-based inverter:

| Temperature | Sustained power |
|---|---|
| 25°C | 4 kW |
| 65°C | About 3 kW |

His points:

- The over-temperature protection acts before the internals are damaged, so a good inverter protects itself. It does that by shutting down.
- In practice he has sites running that size of inverter at a steady 3,500 W in rooms with no cooling, without trouble.
- Short bursts above the rating are not a problem on a well built unit. Sustained load in a hot room is.

So an inverter that carries your load easily at night can shut down under the same load on a hot afternoon. Size it for the temperature of the room it will live in.

## Heat ages batteries

**Lithium.** Niyi Solar lists temperature first among the causes of LiFePO4 degradation, and notes there is little to be done about it in the tropics short of a temperature-controlled room or battery box. bigbrovar's figures: the chemistry is designed for about 27°C, and serious capacity loss begins above roughly 45°C. A Nigerian battery room commonly sits at 35 to 40°C.

His response is to charge more gently in a hot room. See [What voltage to charge LiFePO4 cells to](/wiki/lithium-batteries/charge-voltage/).

**Tubular.** Heat is one of the main causes of early death in lead acid batteries too. A hot battery also self-discharges faster. This is part of why the Indian tubular makers specify a lower charge voltage than Western ones. See [Charging tubular batteries](/wiki/tubular-batteries/charging-tubular-batteries/).

## Dust

bigbrovar asked Victron about fine dust and was told:

- Dust, high humidity and corrosive air can shorten the life of its units.
- The designs are not made for extreme environments.
- The system should be built into a cabinet that is ventilated through filters, so fine dust does not build up inside.
- In another message, it suggested air conditioning to bring the room temperature down.

His inverter was not outdoors. It was on an enclosed balcony with one small opening, and dust still got in.

The lesson applies to any brand: an inverter pulls air through itself to stay cool, and whatever is in that air ends up inside it.

## Choosing the place

Drawing those together:

- **Cool and shaded.** Not against a wall that takes the afternoon sun, and not under a hot roof.
- **Ventilated.** Air has to be able to move through the room, not only around the inverter.
- **Clear of the walls.** Leave the clearance the manual asks for, especially on the side where the fan is. bigbrovar had to plan around an inverter whose fan side would sit about 200 mm from a wall, and considered cutting an opening and fitting an inlet fan.
- **Dry and clean.** Away from kitchens, bathrooms and anything that makes dust.
- **Close together.** Keep the battery near the inverter, so the high current cable is short. See [Connecting the battery to the inverter](/wiki/wiring-and-protection/connecting-the-battery-to-the-inverter/).
- **Reachable.** You should be able to get to every breaker and read every display without moving anything.

If the only room available is hot, the options are the ones Victron gave: a filtered, ventilated cabinet, or cooling the room. bigbrovar's comment on that advice is that it raises the real cost of owning premium equipment here. Count it before you buy.

## Flooded batteries need ventilation for another reason

Tubular and other flooded batteries give off hydrogen while charging. Keep the battery room ventilated, and keep flames, sparks and cigarettes away from it.

## Check for heat after installing

bigbrovar's habit after every installation: run the system at a good load and go round checking whether any joint, cable or breaker is running hot.

- A connection that is warm under load is loose, badly crimped or undersized.
- A breaker that runs hot at half its rating is a poor one. He has found cheap DC breakers that do exactly that, and others that stay cool at the same load.
- Heat at a joint comes before fire. Fix it before you leave the system unattended.

Repeat the check after the first few weeks, once the connections have been through some heating and cooling.

## What the makers publish

*This section is from published sources, not from group posts.*

- **Batteries and temperature.** Trojan's guidance for flooded batteries is to lower the charge voltage by 0.005 V per cell for every 1°C above 25°C, which is 0.03 V per degree for a 12 V battery. It is the maker's own acknowledgement that a hot battery must be charged differently.
- **Your own manual comes first.** Every inverter and battery manual gives an operating temperature range, the clearances to leave around the unit, and whether it may be installed outdoors. Those figures are conditions of the warranty.

Source: [Trojan battery maintenance](https://www.trojanbattery.com/battery-maintenance).

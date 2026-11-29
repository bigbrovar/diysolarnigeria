---
title: Troubleshooting
description: Common symptoms on a solar system, their likely causes as explained by members of the DIY Solar Nigeria group, and where to read more.
contributors: [bigbrovar, Niyi Solar, AshipaEk0, Gbenro]
discussed: March 2023 to November 2026
sidebar:
  order: 4
---

*From posts by bigbrovar, Niyi Solar, AshipaEk0 and Gbenro in the DIY Solar Nigeria group (March 2023 to November 2026), collected by symptom.*

**Something is wrong with my system. Where do I look?**

Find the symptom, read the likely cause, and follow the link for the full explanation.

:::danger
If you smell burning, see melted insulation, or get a shock from anything, switch the system off and call a qualified electrician. Do not diagnose a live fault yourself.
:::

## The inverter trips or shuts down

| Symptom | Likely cause | Read |
|---|---|---|
| Trips when the fridge, freezer, pump or air conditioner starts | Start-up surge. The appliance draws several times its running power for a moment. | [Pumps, fridges, heaters and other heavy loads](/wiki/appliances/pumps-fridges-heaters-and-heavy-loads/) |
| Trips or goes into error when mains supply returns | A neutral shared between the inverter's circuits and the mains circuits, or live and neutral swapped somewhere on the mains side. Niyi Solar names this as the usual story behind it. | [Moving house loads onto the inverter](/wiki/wiring-and-protection/moving-loads-onto-the-inverter/) |
| Shuts down on hot afternoons under a load it carries at night | Heat. An inverter's rating falls as it gets hotter. Niyi Solar's example is a 5 kVA unit rated for 4 kW at 25°C and about 3 kW at 65°C. Its over-temperature protection acts before any damage is done. | [Where to install the inverter and battery](/wiki/wiring-and-protection/where-to-install-the-equipment/) |
| Overloads below its rated power | Many inverters deliver less than their label. AshipaEk0: a unit sold as 3.5 kW may give 2.8 to 3 kW. Motor loads also use up capacity without doing useful work. | [What to check before you buy](/wiki/buying/what-to-check-before-you-buy/) |
| RCD trips constantly | A second neutral to earth bond somewhere, a shared neutral, or wiring faults that were always there. | [Earthing](/wiki/wiring-and-protection/earthing/) |
| Everything stays off in full sun after a flat battery | On an AC-coupled system, a deadlock. The grid-tie inverter is waiting for a waveform the battery inverter is no longer producing. | [AC coupling](/wiki/inverters/ac-coupling/) |

For overloads, Niyi Solar's approach on inverters with two outputs is to put essentials on one and large loads on the other. When the inverter nears its limit it drops the large loads, and the lights stay on.

## Lithium battery

| Symptom | Likely cause | Read |
|---|---|---|
| Charging stops early, with one cell much higher than the rest | The cells are out of balance. One fills first and the BMS stops the charge to protect it. | [Fixing cell imbalance on a JK inverter BMS](/wiki/lithium-batteries/fixing-cell-imbalance-jk-bms/), then [Top balancing lithium cells](/wiki/lithium-batteries/top-balancing/) |
| The battery percentage is clearly wrong | The percentage is an estimate. See below. | [The BMS](/wiki/lithium-batteries/the-bms/) |
| Settings act at the wrong voltage | The BMS voltage reading is off. bigbrovar's example is a battery really at 54.1 V reported as 55.0 V. Calibrate it. | [The BMS](/wiki/lithium-batteries/the-bms/) |
| Inverter and battery will not communicate | The two sides do not implement the same protocol properly, which is common when brands are mixed. | [Connecting the battery to the inverter](/wiki/wiring-and-protection/connecting-the-battery-to-the-inverter/) |
| One of two paralleled packs is doing all the work | Unequal cable lengths, or packs of very different size or state of charge. | [Connecting the battery to the inverter](/wiki/wiring-and-protection/connecting-the-battery-to-the-inverter/) |

### Why the percentage drifts

AshipaEk0's explanation: the BMS does not measure how full the battery is. It counts.

- You tell it the capacity, for example 300 Ah, and the voltages that mean empty and full.
- From then on it adds the amp-hours going in and subtracts those going out, and shows the result as a percentage.
- The cells may hold more or less than the figure you entered. The BMS has no way of knowing.
- The count drifts by a few amp-hours over time, and was never exact, because charging has losses.

His conclusion: stop obsessing over the percentage on the BMS display. A full charge now and then lets the count reset itself.

### Reconnecting a paralleled pack

bigbrovar's warning about packs of very different sizes in parallel, such as 100 Ah beside 300 Ah. It works day to day. The danger is a fault: if the small pack's breaker trips and it later comes back on line at a different voltage, the large pack pushes an unrestricted current into it.

Before reconnecting any pack to a live bank, bring the two to the same voltage.

## Tubular battery

| Symptom | Likely cause | Read |
|---|---|---|
| Voltage drops a full volt soon after the load comes on | Normal sag. It falls early and then holds. Only the resting voltage shows the state of charge. | [Getting the most from tubular batteries](/wiki/tubular-batteries/getting-the-most-from-tubular-batteries/) |
| Runs down faster than it used to | Undercharging. Check that the absorption voltage is right and is held for at least 2 hours. | [Charging tubular batteries](/wiki/tubular-batteries/charging-tubular-batteries/) |
| A new battery performs badly from the first day | It may have sat uncharged for months after filling, or hold less than its label. | [What to check before you buy](/wiki/buying/what-to-check-before-you-buy/) |
| Battery runs hot while charging | Too much charge current for its size. | [Charging tubular batteries](/wiki/tubular-batteries/charging-tubular-batteries/) |

## Solar production

| Symptom | Likely cause | Read |
|---|---|---|
| Panels never reach their rated power | Expected. Plan on about 70% of the label. | [Sizing a system in four steps](/wiki/plan-your-system/sizing-your-system/) |
| Output is low although the sun is out | The battery is nearly full and accepting little, the panels are dirty, or the tilt and direction are poor. | [Panel orientation and tilt](/wiki/panels/orientation-and-tilt/) |
| Production collapsed for days in the rains | Weather. Extra panels do little on the worst days. | [Getting through the rainy season](/wiki/plan-your-system/getting-through-the-rainy-season/) |
| A surge protector on the solar side has melted | Its voltage rating is too close to the string's voltage. | [Surge protection](/wiki/wiring-and-protection/surge-protection/) |
| A PWM controller charges poorly | The panel voltage is too close to the battery's once the panels are hot. | [MPPT or PWM charge controller?](/wiki/panels/mppt-or-pwm/) |

## Shocks and wiring

| Symptom | Likely cause | Read |
|---|---|---|
| An appliance gives a shock | A missing or broken earth, or leakage in the appliance. Stop using it until it is found. | [Earthing](/wiki/wiring-and-protection/earthing/) |
| Voltage on the neutral | A fault on the supply or in the wiring. Adding earth rods hides it and does not fix it. | [Earthing](/wiki/wiring-and-protection/earthing/) |
| A cable, lug or busbar is hot | Undersized cable, a loose or badly crimped connection, or a part used above its rating. Switch off and fix it. Heat comes before fire. | [Where to install the inverter and battery](/wiki/wiring-and-protection/where-to-install-the-equipment/) and [Connecting the battery to the inverter](/wiki/wiring-and-protection/connecting-the-battery-to-the-inverter/) |
| A circuit is live with its breaker off | A shared neutral, or the inverter feeding a board that was thought to be on mains only. | [Moving house loads onto the inverter](/wiki/wiring-and-protection/moving-loads-onto-the-inverter/) |

## Error codes

Error codes are specific to each inverter, and the meaning is in its manual. Gbenro's general point, answering a member about one such code, is that most of them come down to a short list: too much current, too much heat, or a problem on the grid side. Many clear themselves once the condition passes. If a code keeps coming back, note what was running and what the weather was doing each time. That pattern usually points to which of the three it is.

## Before you ask the group

A good question gets a good answer. Give:

- the inverter, battery and panel details
- your settings
- what was running when it happened
- readings, if you have them: battery voltage, load, and each cell's voltage for lithium

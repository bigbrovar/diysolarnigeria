---
title: MPPT or PWM charge controller?
description: What each kind of charge controller does, when a PWM controller can still be right, and how to spot one that is not what its label says.
contributors: [bigbrovar, Niyi Solar, AshipaEk0]
discussed: April 2024, August 2024, May 2026
sidebar:
  order: 3
---

*From posts by bigbrovar, Niyi Solar and AshipaEk0 in the DIY Solar Nigeria group (April 2024 to May 2026).*

**Which kind of charge controller should I buy?**

For almost every system today, MPPT. The reasons are below, along with the narrow case where PWM still works.

## What the two kinds do

- **PWM** connects the panel more or less directly to the battery and switches the connection on and off to control charging. The panel is pulled down to the battery's voltage. Any voltage the panel has above that is lost.
- **MPPT** finds the voltage at which the panels give their most power and converts it down to battery voltage, turning the extra voltage into extra charging current.

That difference decides everything else.

## Why MPPT wins

bigbrovar's case, looking at the whole system from panel to battery and not only at the charging step:

- **More energy.** An MPPT controller can outperform a PWM one by about 30%.
- **Modern panels suit it.** Ten or fifteen years ago, low voltage panels that matched a battery were common. Most panels sold now are designed for higher voltages.
- **High voltage strings.** MPPT lets you wire panels in series and bring the power down at high voltage and low current. That means thinner cable and lower losses. With PWM you are forced to carry high current, and what you save on the controller you spend on cable.
- **Heat.** Every panel loses voltage when it is hot. On a PWM system that loss can wipe out the small margin between panel and battery voltage, leaving the panel at or below the voltage of the battery it is meant to charge. A high voltage string has room to spare.
- **It matches the rest of the system.** A system is as strong as its weakest point. If you are paying for efficient panels, an efficient inverter and a lithium battery, the controller should not be the part that wastes energy.

His conclusion: PWM belongs only in a very small dedicated system, such as a 12 V battery with one panel of about 21 V.

## When PWM can be as good

Niyi Solar's qualification is that PWM can perform as well as MPPT if the system is designed for it. The panel voltage has to be matched to the battery with only just enough margin:

**Panel voltage = battery absorption voltage + voltage drop in the cable + 5 to 6 V of headroom**

His points on what that costs you:

- **Your choice of panels is limited** to those that happen to fit that sum.
- **Miss the sum and you lose efficiency.** On a long cable run you may also need very thick cable.
- **It gets harder as the system grows.** The larger the system, the harder it is to make PWM match MPPT.
- **MPPT removes the problem.** Almost any set of matched panels works, as long as the string voltage is in the controller's range.

He also notes that the tracking only matters during bulk charging. Once the battery is in absorption and accepting less current, both kinds are simply holding a voltage.

So the two views meet. PWM is workable in a small, carefully matched system. MPPT is the practical choice for everything else.

## A 60 A controller that is not 60 A

AshipaEk0's warning: many generic PWM controllers labelled 60 A are 10 A or 20 A units inside. Three ways to tell:

1. **Size and weight.** A real 60 A controller needs a large aluminium heatsink to get rid of heat. If it is small, light or all plastic, it is not 60 A.
2. **Price.** A professional 60 A controller is priced accordingly. A very cheap one is not what it says.
3. **Terminals.** A real 60 A unit has heavy terminals that accept 16 mm² or 25 mm² cable. Small, flimsy terminals would melt at 60 A.

His view is that by the time you need 60 A, the losses of PWM, often 20 to 30%, make MPPT the better buy anyway.

## What a controller does not do

bigbrovar's reminder: a charge controller regulates voltage. It does not, in general, limit how much current goes into the battery during bulk charging. Matching the array to what the battery can accept is your job as the designer. See [Sizing panels to a charge controller](/wiki/panels/sizing-panels-to-a-charge-controller/) and [Charging tubular batteries](/wiki/tubular-batteries/charging-tubular-batteries/).

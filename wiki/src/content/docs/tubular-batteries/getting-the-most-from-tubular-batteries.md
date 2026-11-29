---
title: Getting the most from tubular batteries
description: The limits of tubular batteries, how bigbrovar designed around them, how to read their voltage, and why new ones disappoint.
contributors: [bigbrovar]
discussed: March 2023, July 2023, August 2023, May 2024, June 2024, October 2024
sidebar:
  order: 2
---

*From posts by bigbrovar in the DIY Solar Nigeria group (March 2023 to October 2024) and on Nairaland (2024), with published sources where marked.*

**Tubular batteries are what many people can afford. How do you make them last?**

bigbrovar ran tubular batteries for years before moving to lithium. His view is that understanding their limits lets you design around them.

## What a small tubular system can do

His own history, from a Nairaland post in 2024:

- **First system:** a 1.2 kW inverter, 480 W of panels and two tubular batteries. It ran a 130 litre chest freezer for about 4 hours a day.
- **Upgrade:** a 2.4 kW inverter and 1.8 kW of panels on the same batteries. That ran a two-bedroom flat completely off-grid for over two years.
- **Across those years,** from 2016 to 2022, his 24 V systems powered a fridge, a freezer, a microwave and an iron.

The battery did not change between the two. The panels and the way he used the system did.

## The limits

| Limit | Figure | What it means |
|---|---|---|
| Depth of discharge | 50% | Use only half the capacity. Going deeper shortens the life. |
| Discharge rate | Capacity ÷ 20 | A 200 Ah battery is designed to deliver 10 A. Draw more and you get less than 200 Ah out of it. |
| Charge rate | 10% to 13% of capacity | See [Charging tubular batteries](/wiki/tubular-batteries/charging-tubular-batteries/). |
| Charge efficiency | About 85% | Roughly 15% of what you put in is lost, so the panels must produce more than you used. |
| Real capacity | Less than the label | He took 20 Ah off the stated figure, sometimes 50 Ah. |

The discharge rate is the one people miss. Four 200 Ah batteries at 48 V are designed for about 480 to 500 W of continuous load. A 1 hp air conditioner uses all of that by itself. His verdict: nothing kills a tubular bank faster than running an air conditioner from it.

## How to design around them

1. **Do an energy audit.** Know what each appliance uses and for how long. His worked example is in [Sizing a system in four steps](/wiki/plan-your-system/sizing-your-system/). It came to about 2,000 Wh a day, which is about 90 Ah from a 24 V bank. He treated his 220 Ah bank as 180 Ah, so 90 Ah put him right at the 50% limit.

2. **Run heavy loads in the afternoon.** Fridges, freezers and other heavy appliances go on while the sun is strong. They use solar power directly and they keep the charge current into the battery at a safe level.

3. **Keep nights very light.** His own night load was about 90 W: a 43 inch LED TV at 20 W on medium brightness, DC ceiling fans at 15 W each, and a small DC standing fan at 10 W. Outside lights were small self-contained solar fence lights, not connected to the inverter at all.

4. **Let the battery fill early.** With a night like that his battery was still at about 70% in the morning. A battery that starts the day at 70% reaches the absorption stage by mid-morning, before the panels hit their midday peak. That is how he ran a 1.8 kW array on two 200 Ah batteries without ever pushing its full output into them.

5. **Size the panels for the refill.** The panels have to put back what you used, plus the 15% charging loss, on a poor day. He plans on 70% of the panels' rated output and 3 to 4 sun hours.

His advice to a member asking about remote monitoring for a struggling tubular system was to fix the balance first. Monitoring shows you the problem, it does not solve it, and the money is often better spent on another panel.

## Slow discharge gives you more

A lead acid battery delivers more total energy when it is discharged slowly, and less when it is discharged fast. This is known as Peukert's law. A 90 W night load on two 200 Ah batteries is far below the 20 hour rate the label is based on, so bigbrovar was getting more out of the bank than its labelled capacity. The air conditioner example above is the same law working against you.

## Reading the voltage

Tubular battery voltage drops a lot under load, and that worries people unnecessarily. bigbrovar's guide for a 12 V battery:

- A full battery taken off charge and put under load can fall to 12.4 V within 30 minutes. That is normal.
- It can stay above 12 V until about 55% full, then drop towards 11.6 V.
- Below 12 V under load does not mean the battery is failing. It is the voltage under that load.
- The only voltage that tells you the state of charge is the resting voltage: disconnect all chargers and loads and let the battery settle for about 4 hours before measuring.

He tested this on his own 24 V, 400 Ah bank with a battery monitor, holding a steady load of about 30 A, a little above the recommended rate:

| Time | Voltage | Capacity remaining |
|---|---|---|
| Start | 25.4 V | 400 Ah |
| After about 1 hour | 24.3 V | 370 Ah |
| After about 2 hours | 24.2 V | |
| Down to half | Held at about 24.1 V | 200 Ah |

The voltage fell by more than a volt in the first hour, which made him fear he had a bad bank. It then barely moved until half the capacity was gone. The early sag is how the battery behaves, not a fault.

This is also why a low-voltage cut-off can mislead. Depending on your loads, 11.5 V to 11.8 V under load on a 12 V battery may be a fair picture of 50% discharged.

## Why a new tubular battery can disappoint

bigbrovar's explanation of the supply chain:

- The batteries are shipped dry from India, which takes three to four months, and are filled with electrolyte in Nigeria.
- The electrolyte is a precise mix of sulphuric acid and distilled water. Many sellers lack the equipment to mix it accurately or to produce distilled water in quantity. He has seen sellers use water collected from air conditioners, and heard of borehole water.
- Once filled, a lead acid battery must be kept charged. Instead it sits in a hot warehouse, then with a sub-dealer, then a retailer, self-discharging for months.

The result is a battery sold as new that may already be sulphated, with electrolyte that is too weak or too strong.

## Peukert's law

*This section is from published sources, not from group posts.*

Peukert's law, published by the German scientist Wilhelm Peukert in 1897, describes how the usable capacity of a lead acid battery falls as the rate of discharge rises. A battery's labelled capacity is true only at the rate it was tested at, which for tubular batteries is usually the 20 hour rate (C20). Discharge it faster and it delivers fewer amp-hours. Discharge it slower and it delivers somewhat more.

For safety when working on flooded batteries, follow the maker's instructions. Trojan's guidance, covered in [Charging tubular batteries](/wiki/tubular-batteries/charging-tubular-batteries/), is to add water only after a full charge.

Source: [Peukert's law](https://en.wikipedia.org/wiki/Peukert%27s_law), Wikipedia. bigbrovar cited the same page in the group.

---
title: "The BMS: what it does and how to choose one"
description: What a battery management system does, why there is no single best one, what to ask before buying, and why it should be the last line of defence.
contributors: [AshipaEk0, bigbrovar]
discussed: March 2024, August 2024, September 2024, September 2025
sidebar:
  order: 4
---

*From posts by AshipaEk0 and bigbrovar in the DIY Solar Nigeria group (March 2024 to September 2025).*

**What does the BMS in a lithium battery do, and how do I pick a good one?**

## What it does

AshipaEk0's description: the BMS is the small control board inside the pack, and it does a lot.

- It regulates the charging and discharging of the battery.
- It protects the cells, by disconnecting when a limit is passed.
- It lets you see the state and condition of each cell.
- It switches the pack on and off.
- On better units, it talks to the inverter.

Most of what a battery's specification sheet promises comes from the BMS inside it, not from the cells.

## There is no single best BMS

AshipaEk0's view is that naming one best BMS would be inaccurate. There is no best one, but there are many poor ones. What separates them:

- **Communication.** Can it talk to your inverter?
- **Rated capacity.** Is its current rating enough for your loads?
- **Ease of use.** Can you connect to it and change settings?
- **Support and upgrades.** Is there anyone to help, and can its software be updated?

His own preference, as someone who builds his own: a BMS he can connect to, read and adjust, with inverter communication. He accepts that not everyone needs that, as long as the battery works.

## What to ask before you buy a battery

1. **Which BMS exactly is inside, and what can it do?** AshipaEk0's complaint about many unbranded ready-made batteries is that the BMS is not a sensible one, and on a lot of them you cannot set up communication with an inverter at all.
2. **Can it be replaced?** A BMS is likely to fail before the cells do. Ask whether you could swap it yourself, or whether someone local can.
3. **Does the maker understand its own product?** Some makers fit a customised BMS with good features. Others do not know what they have put in their packs and cannot help you when it goes wrong.

bigbrovar makes a related point. Many makers at the lower end of the market are traders who assemble packs and know little about the chemistry. A BMS only protects a battery as well as the person who configured it understood LiFePO4.

## The BMS is the last line of defence

bigbrovar borrows a term from security work: defence in depth.

1. **First layer: the inverter and charge controller.** Set them to charge with the right voltage and current, and to stop discharging at the right voltage.
2. **Last layer: the BMS.** It confirms the battery really is being charged within safe limits, and disconnects when a limit is passed.

His comparison is a good defence and a good goalkeeper. Each needs the other. You do not want the BMS to be the thing that regulates a badly set charger every day.

He also warns against treating a BMS as a cure for everything. It protects a battery well only when:

- it was configured by someone who understands LiFePO4
- the inverter's settings match the BMS settings
- where the two communicate, both sides implement the protocol properly, which is often not the case when brands are mixed

## Check that the BMS is reading the right voltage

A BMS is not a precision instrument. bigbrovar's example: a battery really at 54.1 V that the BMS reports as 55.0 V. Every setting on this page then acts at the wrong point.

His fix is to calibrate the BMS voltage against an accurate meter. A multimeter that shows three decimal places above 50 V is rare and expensive. His workaround is a battery internal resistance tester such as the YR1035+, which reads voltage finely enough and is useful to own anyway.

## The common DIY brands

bigbrovar's notes from 2024:

- JK and JBD are generally well regarded for reliability. Daly has a weaker reputation for durability.
- JK is often preferred for its 2 A active balancer. JBD has a 0.3 A passive balancer, though it is considered easier to use and has a longer Bluetooth range.
- The JK inverter BMS can talk to many inverters, and has CAN ports for linking battery packs and for monitoring.

Do your own checks before buying. See [Top balancing lithium cells](/wiki/lithium-batteries/top-balancing/) for why the balancer's size matters.

## Talking to the inverter

Where the BMS and the inverter communicate, the battery reports its state of charge, voltage, current, temperature and alarms, and can direct how it is charged. See the battery communication section of [Connecting the battery to the inverter](/wiki/wiring-and-protection/connecting-the-battery-to-the-inverter/).

Communication between brands is not guaranteed to work well. Check that your inverter and your BMS support the same protocol before you buy either.

---
title: "AC coupling: adding solar on the AC side"
description: What AC coupling is, when a grid-tie or micro inverter on your inverter's output makes sense, how frequency shifting keeps it safe, and the traps to avoid.
contributors: [Niyi Solar, bigbrovar]
discussed: June 2023, May 2024, September 2025, October 2025, February 2026
sidebar:
  order: 2
---

*From posts by Niyi Solar and bigbrovar in the DIY Solar Nigeria group (June 2023 to February 2026) and by bigbrovar on Nairaland (September 2025), with published sources where marked.*

**Can I add panels through a grid-tie or micro inverter instead of another charge controller?**

Yes, on an inverter that supports it. This is an advanced setup. Done properly it is the most efficient way to run large daytime loads. Done carelessly it overcharges batteries.

## Two ways to connect panels

- **DC coupling** is the usual way. Panels feed a charge controller, which charges the battery. The inverter then turns battery power into AC for the house.
- **AC coupling** puts a grid-tie inverter, or micro inverters, on the AC output of your battery inverter. The panels' power goes straight to the house loads as AC.

## Why do it

Niyi Solar's case for it, where there are large daytime loads:

- **Fewer conversions.** With DC coupling, daytime power goes from the panels, through the battery side, and back out as AC. He puts the loss through those steps at about 15%. An AC-coupled inverter feeds the loads directly, with about 2% lost.
- **More daytime capacity.** The two inverters add up. His example is running up to 9 kVA of loads on a 5 kVA battery inverter with a grid-tie inverter beside it, when there is enough sun and with no help from the grid.
- **It can still charge the battery.** A bidirectional battery inverter sends surplus power from its AC output back into the battery.

bigbrovar's reason on his own system was simpler. A 2.2 kW micro inverter on the AC side took part of the heavy load off his main inverter, and let him add panels without buying another charge controller. He describes it as quick and cheap.

## How the battery inverter keeps control

A grid-tie inverter only produces power when it can sense a proper AC waveform to lock on to. Your battery inverter provides that waveform. It also has to be able to tell the grid-tie inverter to back off when the battery is full and the loads are small.

It does that by **frequency shifting**. The battery inverter raises the frequency of its AC output slightly, and the grid-tie inverter responds by reducing its output.

Both sides have to support this. bigbrovar's point is that it works across brands because it follows an open standard, which the major battery inverters and micro inverters implement. It is the same principle that lets a BMS from one maker talk to an inverter from another.

## Check that the response is switched on

This is the trap bigbrovar fell into. His micro inverter arrived with its frequency response not enabled. Without it, the micro inverter keeps producing at full power whatever the battery inverter signals, and nothing stops the battery overcharging.

His advice from that experience:

- **Confirm the setting before you rely on the system.** Do not assume it is on.
- **You may need installer-level access** to the inverter's settings to enable it.
- **Never disable anti-islanding protection** on a grid-tie inverter to get it working.
- **Until it is confirmed, do not use it.** He switched his off until the setting was sorted out.

## Avoid a deadlock

Niyi Solar on a failure that catches people out:

1. The battery runs low overnight and the battery inverter shuts down to protect it.
2. Morning comes. The grid-tie inverter waits for an AC waveform that is no longer there.
3. Nothing restarts, and the house stays dark in full sunshine.

His answers:

- **Keep one DC-coupled charge controller in the system**, or a generator that can start it, so the battery can recover without the grid-tie inverter.
- **Disconnect the loads, not the inverter, when the battery is low.** Use a contactor that drops the loads at low battery while the battery inverter and the grid-tie inverter stay running. On an inverter with two outputs, put the grid-tie inverter on one and the loads on the other.

## Three-phase needs care

Niyi Solar's warning about three-phase grid-tie inverters: they belong where the three phases carry balanced loads, such as a factory with three-phase machinery. In a hotel, a supermarket or a house where the phases are unbalanced, the grid-tie inverter produces to match the most heavily loaded phase, and the surplus on the other phases can overcharge the battery.

To protect the battery, the battery inverter then shifts the frequency sharply. The symptoms are flickering lights, motors running erratically, and fridges and air conditioners that do not cool properly.

His fix is to set the charge limit lower, so the battery is never quite full, and to make the frequency response gentler. He adds that this is not a job for the untrained. Design it properly from the start.

## Victron's rules for AC coupling

*This section is from published sources, not from group posts.*

Victron publishes the clearest set of rules, and the reasoning applies to other brands:

- **The Factor 1.0 rule.** The peak power of the solar on the AC output must not exceed the VA rating of the battery inverter. A 3,000 VA inverter can take up to 3,000 Wp, and an 8,000 VA unit up to 8,000 Wp.
- **Why the rule exists.** The battery inverter has to regulate that power, to avoid overcharging the battery and overloading itself.
- **Frequency shifting has to be set up on both sides.** Most brands of grid-tie inverter can be used, but they must be configured to respond to it. The setting is often called island mode or micro-grid mode. Victron's own inverters do not shift frequency on factory settings either. It has to be configured.
- **Keep some DC-coupled solar.** Victron gives the same reason as above: to recover from a deadlock in a system that has only AC-coupled solar.
- **No such limit applies to DC-coupled solar** through a charge controller.

Source: [Victron, AC-coupling and the Factor 1.0 rule](https://www.victronenergy.com/live/ac_coupling:start).

---
title: Three-phase homes
description: How three-phase supply reaches a Nigerian house, why many houses are looped onto one phase, and what that means for an inverter.
contributors: [Niyi Solar, Sanusi, Gbenro, AshipaEk0]
discussed: June 2023, January 2024, February 2024, May 2024, January 2026, November 2026
sidebar:
  order: 7
---

*From posts by Niyi Solar, Sanusi, Gbenro and AshipaEk0 in the DIY Solar Nigeria group (June 2023 to November 2026).*

**My house has a three-phase supply. Do I need a three-phase inverter?**

Usually not. Most homes with a three-phase supply are best served by a single-phase inverter feeding the circuits you choose to back up.

:::danger
Work on a three-phase board is for a qualified electrician. A mistake between phases is far more violent than a mistake on a single phase.
:::

## How three-phase reaches the house

Niyi Solar's description of what is actually on the pole:

- The transformers are almost always three-phase, and the service cable to the house is three-phase all the way to the main distribution board.
- The quality of supply differs between phases. One may have good voltage while another is poor or dead.
- So many houses are **looped**. The load side of the main isolator is linked so that one phase, the one with the best voltage, feeds all three sections of a board that is still wired for three phases.
- People with a three-phase diesel generator prefer this, since the board still has to receive three phases when the generator runs. People with a single-phase petrol generator may loop the load side of the changeover switch as well.

His warning is that these schemes do not work in the long run. The transformer, already degraded, gets worse, fails, is patched and fails again, and everyone on it ends up with terrible supply.

AshipaEk0 notes one real benefit of a proper three-phase supply: it lets you spread heavy loads across the phases. Heavy sustained current on one phase is what burns wiring and even meters.

## A single-phase inverter is usually right

- **Gbenro:** single-phase inverters suit homes and small businesses, are simpler and cost less. Three-phase inverters are for large motors and industrial equipment that need three phases.
- **Sanusi's house** is the working example. It is wired for three phases but powered from one. His inverters are single-phase: one bank for indoors, one for outdoors, and separate units for car chargers.

Sanusi's point about electric car charging applies to any big load. You do not need three phases for it unless you want to charge very fast, at about 21 kW. He limits his chargers to 16 A, about 3.5 kW each, and prefers slow charging.

## Do not feed the inverter into one phase of the main board

A shortcut some installers use is to put the inverter's loads on one phase of the three-phase board and feed the inverter into it, while mains still passes on the other two. Niyi Solar's objection is that a distribution board is meant to carry one supply at a time. A third source, such as an inverter, needs its own distribution or a way to switch over completely. See [Moving house loads onto the inverter](/wiki/wiring-and-protection/moving-loads-onto-the-inverter/).

## When three-phase equipment is the answer

- **Real three-phase loads.** Machinery that needs all three phases.
- **Balanced loads.** Niyi Solar's rule for three-phase grid-tie inverters is that they belong where the three phases carry equal loads, as in a factory. In a house, hotel or supermarket the phases are never balanced, and that causes trouble. See [AC coupling](/wiki/inverters/ac-coupling/).
- **High voltage batteries.** Gbenro notes that high voltage battery systems usually pair with three-phase inverters, and that they earn their place on three-phase sites and larger installations, not in a home under 10 kVA. See [What to check before you buy](/wiki/buying/what-to-check-before-you-buy/).

## In short

| Your situation | What members do |
|---|---|
| Three-phase supply, ordinary household loads | A single-phase inverter with its own board for the backed-up circuits |
| Three-phase supply, a few very heavy loads | Spread them, or give them a second single-phase inverter |
| Machinery that needs three phases | A three-phase system, designed by a professional |

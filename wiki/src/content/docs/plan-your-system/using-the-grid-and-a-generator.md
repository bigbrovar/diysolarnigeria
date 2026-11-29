---
title: Using the grid and a generator
description: How to charge from the grid without stressing your wiring, where a generator still fits in a solar system, and the earthing rule when one is connected.
contributors: [AshipaEk0, bigbrovar, Niyi Solar]
discussed: June 2023, August 2023, January 2024, May 2024
sidebar:
  order: 6
---

*From posts by AshipaEk0, bigbrovar and Niyi Solar in the DIY Solar Nigeria group (June 2023 to May 2024).*

**I have solar. How should I still use the grid and my generator?**

As backups you control. bigbrovar's phrase for both is that they are still your friends.

## Charging from the grid

Most inverters let you set how hard they charge from the grid. AshipaEk0 explains the two settings usually found:

1. The maximum charging current taken from the grid alone.
2. The maximum total charging current from the grid and the panels together.

His advice is to set the first one modestly:

- **Charging current on the battery side means real current on the mains side.** Charging at 80 A into the battery draws 15 A or more from the mains, continuously, for hours.
- **House wiring is often not up to it.** He never assumes a house's wiring is of good quality. In many homes an electric cooker, which draws about 13 A, already burns wires, sockets, breakers or fuses. Meters have been burnt by sustained high current too.
- **The inverter may not deliver it anyway.** Set to 80 A, it will often cut the current back because of heat, so a high setting can simply waste energy.

His figure for a home: cap charging from the grid alone at **40 A**. Go to 60 A only if you are sure of your wiring. Higher currents belong in large installations that were prepared for them.

Two more limits apply:

- **The battery's own limit.** For tubular batteries that is 10% to 13% of capacity. See [Charging tubular batteries](/wiki/tubular-batteries/charging-tubular-batteries/).
- **Combining grid and solar** is easier on the wiring than taking the whole charge from the grid.

## When to use the grid

- **In the rainy season.** bigbrovar's observation is that public supply tends to improve then. Switch on the inverter's grid charging and use it to top up the battery.
- **Overnight, on purpose.** If the battery cannot carry the night, there are better and worse ways to bring in the grid. See [Stretching the battery through the night](/wiki/plan-your-system/stretching-the-battery-overnight/).
- **Before a poor day.** See [Getting through the rainy season](/wiki/plan-your-system/getting-through-the-rainy-season/).

## Protect the grid input

The grid is where surges and bad voltage come in. bigbrovar's grid input board runs in this order: an over and under voltage protector, a breaker, a Type 2 surge protector, another breaker, then the inverter. See [Surge protection](/wiki/wiring-and-protection/surge-protection/).

## Where the generator fits

bigbrovar: going solar does not mean giving the generator away.

- **It is the last resort, and a cheap one.** It only has to run when bad weather and no grid supply happen together. Depending on where you live, that is a handful of days a year. Even at today's fuel prices, a short run on those days costs little.
- **It can restart a stalled system.** Niyi Solar's advice for AC-coupled systems is to keep a generator, or one ordinary charge controller, available to bring the battery back after a deep discharge. See [AC coupling](/wiki/inverters/ac-coupling/).

When charging from a generator, set the charging current low enough that the generator can carry the house and the charger together.

## Earthing when a generator is connected

Niyi Solar on the neutral to earth bond, which must exist in only one place:

- If the generator feeds a board that already has a neutral to earth bond, **do not add a second one**.
- If your only bond is back at the supply meter, the place for one is a board on the generator's output.
- **Never make this bond inside an inverter.** Where an inverter needs one, it is built in at the factory.

Have an electrician confirm which case you are in. See [Earthing](/wiki/wiring-and-protection/earthing/).

## A changeover, not a shared board

A distribution board should receive one supply at a time: grid or generator, never both. That is what the changeover switch is for. The inverter's loads have their own board. See [Moving house loads onto the inverter](/wiki/wiring-and-protection/moving-loads-onto-the-inverter/).

---
title: What voltage to charge LiFePO4 cells to
description: Why many members charge LiFePO4 below the maximum, the settings they use, and where they disagree.
contributors: [bigbrovar, Niyi Solar]
discussed: April 2024
sidebar:
  order: 1
---

*From posts by bigbrovar, Niyi Solar. Discussed in the group: April 2024.*

**The cell maker says 3.65 V per cell. Why do experienced members charge to less?**

## The short answer

A LiFePO4 cell works between about 2.5 V (empty) and 3.65 V (full), but the curve is very flat in the middle and steep at the ends. bigbrovar's summary: at 3.5 V the cell is already about 98% full. The last 0.15 V adds roughly 2% of capacity, and that top end is where the cell is most stressed. Stopping at 3.5 V or a little below gives up a negligible amount of capacity for a longer life.

## What members actually use

| Member | Charge voltage per cell | Other settings |
|---|---|---|
| bigbrovar | 3.48 V (previously 3.52 V) | Disconnect at 3.0 V per cell. He treats this as using about 80% of capacity. |
| Niyi Solar | 3.43 V to 3.45 V | 2 hour absorption. Active balancer on at 3.42 V and off at 3.375 V. |

For a 16-cell (48 V) battery, 3.45 V per cell is 55.2 V and 3.48 V per cell is 55.7 V.

Niyi Solar's point is that there is no single ideal charge voltage. What matters is the combination of three settings, chosen with your long-term goal in mind:

1. Charge voltage
2. Absorption time
3. When the balancer switches on and off

His other figures:

- With a passive balancer, switching on at 3.45 V works. Some professionals he respects start at 3.42 V.
- Target a cell voltage difference of 10 to 15 mV for large prismatic cells (280 Ah).
- For poor quality cells, a looser 30 mV target has given people better stability.
- If you want to stop short of full, charge a 16-cell pack to about 54 V (3.375 V per cell). Conventional wisdom is that a cell cannot reach full below about 3.4 V.

## Voltage, not percentage

Niyi Solar: state of charge is an approximation for people. Voltage is what drives the chemical reactions that store energy, and there are voltages at which harmful reactions begin. Charging is a chemical process driven by voltage. An aggressive charge profile is why the same battery can show a different apparent capacity on different days.

He adds that LiFePO4 does not like to sit fully charged for long periods. Where the grid is nearly always available and the battery is really a backup, he sets the target below 3.45 V per cell.

## Does charging lower really make cells last longer?

Members do not agree, and bigbrovar set out both camps:

- **Use the full range.** Cells will die of age anyway. An EVE 280 Ah cell is rated for 6,500 cycles from 0 to 100% at 0.5C. At one cycle a day that is about 17 years, and it still has 80% of its capacity afterwards. Being gentle may not add anything beyond that.
- **Be conservative.** Charge to about 3.45 V and hope to extend the life by reducing stress.

His own position is in between, and it turns on heat. LiFePO4 is designed for about 27°C, and one cell engineer he cites puts serious capacity loss above roughly 45°C. In a Nigerian battery room at 35 to 40°C he charges gently. In a cool or air-conditioned room he would charge up to 3.6 V.

Two more points from him:

- Unlike lead acid, lithium is not harmed by sitting partly charged. Charging below full has no downside beyond the small capacity you give up.
- Charge rate matters too. Keep charge and discharge below 0.5C, which is 140 A for a 280 Ah cell.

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

## BMS choice

bigbrovar's notes from 2024 on the common DIY brands:

- JK and JBD are generally well regarded for reliability. Daly has a weaker reputation for durability.
- JK is often preferred for its 2 A active balancer. JBD has a 0.3 A passive balancer, though it is considered easier to use and has a longer Bluetooth range.
- The JK inverter BMS can talk to many inverters, and has CAN ports for linking battery packs and for monitoring.

Do your own checks before buying. See [Top balancing lithium cells](/wiki/lithium-batteries/top-balancing/) for why the balancer's size matters.

## Cells swell if they are not compressed

Niyi Solar's warning to people who charge hard: some prismatic cells expand when charged and contract when discharged, and that repeated movement can take around 1,000 cycles off their life. It also strains the terminals and internal connections.

Manufacturers recommend clamping the cells in a fixture, assembled at about 50% state of charge. He noticed the effect himself when top balancing his first set: the cells visibly shifted when he loosened the busbars. Many local pack builders skip compression. The Chinese pack builders all use some form of it.

## What a cell maker's data sheet says about compression

*This section is from published sources, not from group posts.*

Large prismatic cells swell slightly as they charge and shrink as they discharge. Builders on the DIY Solar Power Forum have discussed EVE's data sheet for its 280 Ah cell at length. The figure they quote from it is a rated life of 2,500 cycles for a cell left free, against 3,500 cycles for a cell held in a fixture applying 300 kgf.

Two practical observations from those threads:

- An unrestrained 280 Ah cell bulges by about 1 mm at the centre of its face between empty and full.
- A fixture set to the right force when the cells are empty presses harder once they are full, so builders use springs to keep the force steady.

Check the data sheet for your own cells. The force, and whether a fixture is called for at all, differs between makers and models.

Sources: [Best practice for 300 kgf fixture, 280 Ah cells](https://diysolarforum.com/posts/623268), and a [later post in the same discussion](https://diysolarforum.com/goto/post?id=604459), DIY Solar Power Forum.

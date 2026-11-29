---
title: Fixing cell imbalance on a JK inverter BMS
description: Step-by-step settings in the JK BMS app to bring an out-of-balance 24 V or 48 V LiFePO4 battery back into balance, and the inverter settings that must match.
contributors: [bigbrovar]
discussed: November 2026
sidebar:
  order: 5
---

*A procedure contributed by bigbrovar, November 2026.*

**One cell in my battery is always higher or lower than the rest, or charging keeps cutting off with an over-voltage alarm. How do I fix it?**

Use this guide if the cells in your 24 V (8-cell) or 48 V (16-cell) LiFePO4 battery are out of balance: one cell is always higher or lower than the rest, or the battery keeps cutting off charge with over-voltage (OVP) alarms. It shows how to change the settings of a JK inverter BMS in the JK BMS app to correct it.

:::danger
These steps change your battery's protection settings. Wrong settings can damage the battery, and changing them may affect its warranty. If the battery is under warranty, ask the supplier before you start. If you are not sure what a setting does, leave it and ask.
:::

For why batteries go out of balance, see [Top balancing lithium cells](/wiki/lithium-batteries/top-balancing/). For what the BMS is doing, see [The BMS](/wiki/lithium-batteries/the-bms/).

## Before you start

You need:

- The JK BMS app on your phone, with Bluetooth on, within a few metres of the battery.
- The settings password, if one has been set.
- Access to your inverter or charger settings.
- The battery idle or charging gently, not under heavy load.

:::caution
Do not tap **LFP**, **NCM/NCA** or **LTO** at the top of the Settings tab. They overwrite all of your settings at once.
:::

## Step 1: connect and open Settings

1. Open the JK BMS app and connect to the battery.
2. If you have more than one battery, check the serial number in the app against the label on the battery you are working on.
3. Tap **Settings** (the gear icon) at the bottom right.
4. Tap **Verify Pwd.** and enter the password if asked.
5. Under **Core Parameters**, check that **Cell Count** shows 8 on a 24 V battery, or 16 on a 48 V battery. If it shows anything else, stop. Something is wrong that settings will not fix.

## Step 2: save your current settings

Screenshot every section of the Settings tab before you change anything, scrolling down until you reach the end. You will need these if you want to go back.

## Step 3: Active Balancer

Scroll to **Active Balancer** and set:

| Setting | Value |
|---|---|
| Balancer | ON |
| Bal. Delta Volt. (V), called Bal. Trig. Volt. in some app versions | 0.010 |
| Bal. Start Volt. (V) | 3.40 |
| Max. Bal. Current (A) | 2.0 |

After typing each value, tap **OK** beside it. A value that is not confirmed with OK is not saved.

## Step 4: Voltage Protection

Scroll to **Voltage Protection** and set these in this order, tapping **OK** after each one:

| Setting | Value |
|---|---|
| Cell OVP (V) | 3.60 |
| Cell OVPR (V) | 3.40 |
| Cell RCV (V) | 3.45 |
| SOC-100% Volt. (V) | 3.449 |

Leave **Cell UVPR**, **Cell UVP** and **PwrOff Volt.** as they are.

## Step 5: Charge Control

Scroll to **Charge Control** and set, tapping **OK** after each value:

| Setting | Value |
|---|---|
| Charge Float Mode | ON |
| RCV Time (H) | 2.0 |
| Cell RFV (V) | 3.35 |

## Step 6: check your changes

1. Close the app completely, then open it and reconnect.
2. Go back to Settings and check every value you changed.
3. Screenshot the sections again, so you have a record of the new settings beside the old ones.

## Step 7: set your inverter or charger to match

The BMS settings only work if your inverter and solar charge controllers charge to the same voltage. Set:

| | 24 V battery (8 cells) | 48 V battery (16 cells) |
|---|---|---|
| Absorption | 27.6 V | 55.2 V |
| Float | 26.8 V | 53.6 V |
| Absorption time | 2 hours | 2 hours |
| Maximum charge current | Below the battery's charge current limit | Below the battery's charge current limit |

- **If your inverter talks to the BMS over CAN:** make sure it is in lithium or BMS mode. On Victron systems, enable DVCC and set the charge voltage limit to the absorption voltage above.
- **If it does not:** set these voltages by hand on the inverter and on every solar charge controller.

These figures are 3.45 V per cell for absorption and 3.35 V per cell for float. See [What voltage to charge LiFePO4 cells to](/wiki/lithium-batteries/charge-voltage/).

## If you have more than one battery

Repeat Steps 1 to 6 on every battery. All batteries connected together must have exactly the same settings. Keep a list of serial numbers and tick each one off as you finish it.

## After one to two weeks

On a sunny day, connect near the end of charging and note the highest and lowest cell voltage.

| Difference between highest and lowest cell | What to do |
|---|---|
| Less than 0.020 V | The cells are balanced. Change **RCV Time** to 1.0. |
| 0.020 V to 0.040 V | Leave **RCV Time** at 2.0 and check again in a week. |
| More than 0.040 V, or OVP alarms are still happening | Settings alone are not fixing it. Export the logs from the app and take them to the battery's supplier, or top balance the pack. See [Top balancing lithium cells](/wiki/lithium-batteries/top-balancing/). |

## Never set

- **Cell OVP** above 3.65 or below 3.50.
- **Bal. Start Volt.** below 3.38, or at 3.45 or above.
- **Bal. Delta Volt.** below 0.005.
- Any cell value outside 2.50 to 3.65.

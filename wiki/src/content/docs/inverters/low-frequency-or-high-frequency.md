---
title: Low frequency or high frequency inverter?
description: The difference between transformer-based and transformerless inverters, which loads suit each, and how to size and house either kind.
contributors: [AshipaEk0, Niyi Solar, bigbrovar]
discussed: May 2024, September 2024, November 2025
sidebar:
  order: 1
---

*From posts by AshipaEk0, Niyi Solar and bigbrovar in the DIY Solar Nigeria group (May 2024 to November 2025).*

**Should I buy a transformer-based inverter or a transformerless one?**

## The two kinds

- **Low frequency (transformer-based).** A large iron-core or toroidal transformer does the work. These are heavy and cost more.
- **High frequency (transformerless).** Power electronics do the work with no large transformer. These are light and cheaper, and nearly every modern all-in-one hybrid is built this way.

AshipaEk0's summary of the market: transformerless hybrids are the way forward. The question is whether your loads suit one.

## Two things to check before you choose

AshipaEk0's test:

1. **What kind of loads do you have?** The biggest advantage of a transformer-based inverter is that it copes better with start-up surges. That means appliances with compressors, motors or large transformers: old freezers, old window air conditioners, surface pumps, submersible pumps of 2 hp and above, and older microwaves. If you plan to run several of these, choose transformer-based.
2. **How hard will you load it?** If your loads will regularly be above about 60% of the inverter's rating, he recommends a transformer-based inverter, ideally one rated at twice your load.

His reason for the second point applies to both kinds. Much of what is on the market sits at the cheap end, and a unit sold as 3.5 kW is more likely to deliver 2.8 to 3 kW in practice.

## Why the views differ

Members do not fully agree on how far to trust transformerless inverters.

**Niyi Solar** is the most cautious:

- In his experience high frequency inverters fail often. He puts the failure rate at 10% or more, though he notes that better components have made them more stable.
- They do not handle surges well, and they are light on built-in protection, so small spikes can kill them.
- Most of them survive because they are never tested. Someone owns a 5 kVA unit, loads it at under 1 kVA on average, and peaks at 3 or 4 kVA.
- By contrast, he has transformer-based installations that have run for years at 70 to 90% of their rating without trouble.

**bigbrovar** takes a middle view. High frequency inverters do not handle surges as well as low frequency ones, but that does not make them unsafe or poor. It means you size them with that in mind.

The practical advice is the same from all three: if you buy transformerless, buy it with plenty of headroom.

## What surge does to an inverter

bigbrovar's explanation uses the air conditioner:

- A non-inverter air conditioner switches its compressor straight from off to full power. For a few seconds it demands five to eight times its rated power. That is inrush current.
- It does this every time the compressor cycles, many times in a day.
- A transformerless inverter is not built for that. Each surge wears its capacitors and switching components a little more.

He runs both kinds of air conditioner at home, on a 10 kVA low frequency inverter. The 2 hp non-inverter unit makes the inverter give off a continuous odd noise while it runs. Nothing dramatic, he says, but you can tell the inverter does not like the load, even though a low frequency inverter is the kind better suited to it.

See [Air conditioners on solar](/wiki/appliances/air-conditioners-on-solar/).

## Dust and heat

Where the inverter lives matters as much as which kind it is. bigbrovar wrote to Victron about fine dust and was told that dust, high humidity and corrosive air can shorten the life of its units, and that the designs are not made for extreme environments. Victron's advice to him was to build the system into a cabinet ventilated through filters, and in another message it suggested air conditioning to bring the room temperature down.

His inverter was not outdoors. It was on an enclosed balcony with one small opening, and dust still got in.

His point for buyers: premium equipment designed for cool, clean climates carries extra costs of ownership here. Plan a clean, cool, ventilated place for any inverter before you buy it.

## In short

| Your situation | Lean towards |
|---|---|
| Several motor or compressor loads, or pumps of 2 hp and above | Low frequency |
| Loads regularly above 60% of the inverter's rating | Low frequency, rated at twice the load |
| Mostly electronics, lighting, inverter air conditioners and inverter fridges | High frequency, with headroom |

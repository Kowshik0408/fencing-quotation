# Fencing Quotation Calculator

A single-page web app that prices a fencing job in seconds. Enter the length, height and materials to get a total with a full cost breakdown.

<img src="docs/screenshot.png" width="600" alt="Calculator with a sample quotation">

## What it calculates

- Mesh cost by type, thickness and mesh size
- Standing and support stones, based on length and spacing
- Barbed wire and kattu kambi (tie wire) by weight
- Labour per stone

## Use it

**[Open the live calculator](https://kowshik0408.github.io/fencing-quotation/)**

There is nothing to install or build. It can be added to a phone's home screen.

## Change the rates

Prices are in rupees and sit at the top of the script in `index.html`: `meshRates`, `stoneRates`, `barbedRates`, `kattuRates` and `labourPerStone`.

# The 2 AM Bowl: how UPES really eats instant noodles

Live site: https://kmaq-fr.github.io/noodle-sensex/

A student survey of instant-noodle habits across the UPES Bidholi and Kandoli campuses (100 responses, 21 Oct to 2 Nov 2026), turned into a small website with an interactive demand, pricing and inventory model for a campus shop.

## What's in it

- **Findings.** Maggi has the most fans (39 of 91 noodle eaters), but its fans eat the fewest packets a week (1.7). Count packets instead of people and Maggi drops to third, behind Top Ramen and Yippee.
- **Shop model.** Pick a hostel, day-scholar or mixed customer base, then change the price, cost shares, price elasticity, ordering cost, holding cost, lead times and service level. The page recalculates:
  - demand = population × packets per head × (price / 20)^elasticity
  - revenue, COGS, operating costs and EBITDA, with a 12-month P&L
  - EOQ = √(2DS/H), safety stock = Z·σ·√LT, reorder point = daily demand × LT + safety stock
- **Data explorer.** Filter the 100 anonymised responses by group and year, and download them as CSV.
- **Python code.** The analysis script used to build the numbers, readable on the page.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site: one self-contained page, no build step |
| `responses_anon.csv` | The 100 survey responses with names, emails and timestamps removed |

## Limitations

Self-selected sample from one university, so the figures describe the people who answered rather than all of UPES. Packets a week and spend were asked as ranges, so averages use the midpoints. The shop model is a planning sketch, not a forecast.

Made by Kabeer Danish, BSc Economics and Finance (Hons.), UPES.

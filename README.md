# LEGO Sets Analysis Dashboard

![Cover](cover.jpg)

**4,385 LEGO sets, three decades of prices, one question: what are you really paying for? The answer changes with the age on the box.**

[See the full project on my portfolio](https://ahmedfakher-analytics.vercel.app/#/projects/lego-product-sales-analysis)

| Sets analyzed | Average pieces | Average price | Licensed sets |
| --- | --- | --- | --- |
| **4,385** | **411** | **$45** | **1,288** |

## Overview

A two-page Power BI report on LEGO sets by theme, price, age and release year, with an explorer page where you can filter the catalog and open a single set.

**The problem:** A catalog this large hides its own shape. Which themes fill the shelves, which ages is it built for, and does a bigger price mean better value?

**The goal:** Show where the catalog is concentrated and how price changes with age and size, so assortment decisions start from facts.

## Dashboard

![LEGO Power BI explorer page with filters, a sortable set table and a detail card for the Eiffel Tower set](Dashboard1.png)
*Set explorer — filter by theme group, theme, age range and price, then inspect an individual set.*

![LEGO Power BI overview page with bar charts by theme and theme group, pie chart by age range and a releases-per-year area chart](Dashboard2.jpg)
*Catalog overview — sets by theme, age range, theme group, total price and sets per year. Older years look small because most of their prices are missing from the source.*

## What the data says

* **The smallest builders pay the most per piece.** Sets for ages 1 to 4 cost about 27 cents a piece. Sets for adults cost about 8 cents. Large, simple pieces for small hands are the expensive ones.
* **Licensed sets lead by a wide margin.** At 1,288 sets, Licensed is 73% larger than the next group, Modern day, at 743.
* **Three quarters of the range starts at age 5 to 9.** That band holds 76% of sets. It also carries the largest total price, although each set averages $34 against $197 for adult sets.
* **City is the biggest theme.** City has 445 sets, ahead of Star Wars (388), Duplo (313) and Friends (296).

## Recommendations

* Use ages 5 to 9 for volume and adult sets for value per sale. They do different jobs on the shelf.
* Compare sets by price per piece and not by price alone when positioning a range.
* Watch how much of the range depends on licenses, since those rights belong to someone else.

## Good to know

The jump in sets after 2008 on the yearly chart comes from missing prices and ages in older records, not from a sudden launch boom. In the full catalog, releases grew steadily from 384 in 2000 to 967 in 2022.

## The data and how it was prepared

A public catalog of 18,457 sets. The dashboard uses the 4,385 that have a price, a piece count, an age and an image, released between 1992 and 2022.

* Kept only sets with a price, piece count, recommended age and image, 4,385 of 18,457.
* Grouped sets into age bands by the minimum recommended age.
* Built 12 DAX measures, including one that connects a price slider to the set table and five that fill the detail card for the selected set.

## Files

* `lego analysis.pbix`: the Power BI report
* `dataset.csv`: the set catalog

## Tools

Power BI, Power Query, DAX

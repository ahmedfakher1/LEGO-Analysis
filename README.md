# LEGO Sets Analysis Dashboard

A Power BI report on 4,385 LEGO sets by theme, price, age and release year, with an explorer page for single sets.

![Overview](Dashboard2.jpg)
![Set explorer](Dashboard1.png)

## Key figures

| Metric | Value |
| --- | --- |
| Sets analyzed | 4,385 |
| Average pieces | 411 |
| Average price | $45 |
| Licensed sets | 1,288 |

## What the data says

* **Sets for the youngest cost the most per piece:** about 27 cents for ages 1 to 4, against 8 cents for adult sets.
* **Licensed sets are 73% ahead** of the next theme group (1,288 against 743).
* **76% of sets start at ages 5 to 9.** They average $34 each, against $197 for adult sets.
* **City is the largest theme** with 445 sets, ahead of Star Wars (388), Duplo (313) and Friends (296).

## Reading the charts correctly

The file holds 18,457 sets. The dashboard uses the 4,385 that have a price, piece count, age and image. Older sets are often missing a price, so the jump after 2008 in the yearly chart is about missing data. In the full file, releases grew steadily from 384 in 2000 to 967 in 2022.

## Files

* `lego analysis.pbix`: the Power BI report
* `dataset.csv`: the set catalog

## Tools

Power BI, Power Query, DAX, data modeling

---
title: "Poverty, turnout and the far right in the 2024 European election"
description: "Do poorer regions vote less, and more for the far right? The 2024 European election in 244 EU regions, by poverty risk and by household income."
pubDate: 2026-11-23
readTime: 6
category: "Datenstorys"
tags: ["Europa", "Wahlen", "Armut", "Data Visualization"]
cover: "../../assets/blog/tm-poverty-turnout-and-the-far-right-in-the-2024-european-election-cover.png"
---

**Stand:** November 2026 · **Autor:** Thomas Massie · **Lesedauer:** ca. 6 Minuten

[Poverty and the Vote](https://thomassie.me/projects/poverty-and-the-vote/) asks two questions of the European Parliament election of June 2024: do people in poorer regions vote less, and do they vote more for the far right?

I wanted to check whether an often imagined causality holds: less income (and with it less education, lower-paid jobs, higher frustration with politics etc.) leads to more right-wing votes. Poverty risk and income are different, but both are often taken as important features explaining why people don’t vote, or turn towards right-wing parties. I chose the 2024 European election as this is a single moment in time, instead of analysing elections from different years. Also, I wanted to get an idea of what turnout etc. looks like across European countries.

The page compares the 244 regions that the EU uses for its regional statistics (NUTS 2) in the 27 member states. A region is only compared with the other regions of its own country, because between countries much more than poverty differs: turnout habits, electoral rules and the parties that stand for election.

“Poorer” means a higher share of people at risk of poverty or social exclusion, a Eurostat measure for 2024. A person counts if their income is below 60% of the national median, if they cannot afford basic things, or if they live in a household where hardly anyone works. The map at the top of the page shows this share for every region, and it can be switched to income, turnout and the far right.

![Map of the EU's regions shaded by the share of people at risk of poverty or social exclusion in 2024](../../assets/blog/tm-poverty-turnout-and-the-far-right-in-the-2024-european-election-1.png)

*The map of Poverty and the Vote: people at risk of poverty or social exclusion by region, 2024. Hatched: no figure. Switzerland is not in the EU and is shown for poverty risk only. Data: Eurostat. Boundaries: © EuroGeographics.*

With poverty risk as the measure, the two questions got two quite different answers.

## Turnout: the same direction almost everywhere

In 17 of 18 countries the regions with a higher poverty risk turned out less in June 2024, and in no country did they turn out more. (Only countries with at least three regions are counted. Belgium and Luxembourg, where voting is compulsory, are left out for turnout.)

However, most countries have only a few regions, and with so few a pattern can easily come about by chance. The result is clear on its own in only four of the 18 countries: only there is the pattern strong enough to show in that country’s regions alone.

So, what can still be said? If poverty risk had nothing to do with turnout, each country would lean one way or the other, roughly like a coin toss. Together, though, so many pointing the same way would hardly happen by chance.

## The far right: no common pattern by poverty risk

“Far right” is not my own judgement here. The page follows the PopuList, a classification of European parties by political scientists, as it stands and without exceptions. Some of its classifications are open to debate, so the page names every list it counts in each country, with its share of the vote. Across the EU, these lists had 26.1% of the valid votes.

In 11 of 19 countries the regions with a higher poverty risk gave the far right more of their votes. However, in four they gave it less, and in four there was little difference. Hence, the countries do not lean the same way as they do for turnout, and, measured by poverty risk, the page finds no common pattern here.

Two of my decisions went into this result. I show France’s overseas regions but do not count them, because they differ from mainland France in too many other ways (with them, France’s far-right pattern all but disappears). And for Belgium I compare only the five Flemish provinces, since the lists counted as far right stand only in the Dutch-speaking electoral college.

## Poverty risk or income

A switch replaces poverty risk with household income per inhabitant, Eurostat’s figures for 2023. Poverty risk and income are two different measures, and Germany is a clear example: poverty risk is highest in Bremen, while income is lowest in the east.

With income, the turnout answer points the same way: lower-income regions turned out less in 14 of 18 countries.

For the far right the count changes. In 15 of 19 countries the lower-income regions voted more for it, in three less, and in one there was little difference. With that count the page no longer speaks of “no common pattern”, and it adds that so many countries pointing the same way would hardly happen by chance.

So, the turnout answer holds with either measure, while the far-right answer depends on how “poorer” is measured.

## Reading the page

The chart behind these counts is “Country by country”, with one small scatter plot per country: poverty risk across, turnout or the far-right share upwards. Each circle is a region, its area the number of registered voters, and hollow circles are regions shown but not counted.

Each panel gives a rank correlation, which compares how the regions rank on poverty risk and on the vote, and below it the range within which that value lies with 90% confidence. A value of zero would mean no link at all. Where the range includes zero, the label is grey and the line dashed, because that country’s regions alone cannot settle the direction. This is the case for most countries, and it is what “clear on its own” refers to above.

The same panels also show how turnout and the far-right share changed from the European election of 2019 to that of 2024. Within countries, neither change shows a common pattern.

![Small scatter plots for twelve EU countries: each region's poverty risk against the change in the far-right share from 2019 to 2024, with a rank correlation and its 90% range per country](../../assets/blog/tm-poverty-turnout-and-the-far-right-in-the-2024-european-election-2.png)

*Twelve of the 19 country panels, here for the change in the far-right share from 2019 to 2024 (percentage points, upwards) against poverty risk (across). Only Poland’s range lies entirely below zero, so only its line is solid. In Belgium, the hollow circles are the regions outside Flanders, shown but not counted. Election results: BLUE\_EP (F. Hublet, CC BY 4.0). Far right as classified by the PopuList.*

These are patterns between regions, not causes. “Poorer regions turned out less” says nothing about how any one person votes.

[Poverty and the Vote](https://thomassie.me/projects/poverty-and-the-vote/) is part of [Europe’s Divides](https://thomassie.me/projects/europes-divides/).

If you spot a mistake, or a flaw in how the page reads the data, I would like to hear about it.

Tags: Europe's Divides, Europe, European election, poverty, turnout, far right, regions, visualization

Share [LinkedIn](https://www.linkedin.com/shareArticle?mini=true&url=https://thomassie.me/2026-11-23-poverty-turnout-and-the-far-right-in-the-2024-european-election/)

---

*Originally published at [thomassie.me/2026-11-23-poverty-turnout-and-the-far-right-in-the-2024-european-election/](https://thomassie.me/2026-11-23-poverty-turnout-and-the-far-right-in-the-2024-european-election/)*

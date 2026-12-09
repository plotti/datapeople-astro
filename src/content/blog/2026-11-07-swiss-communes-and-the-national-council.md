---
title: "How often the Swiss vote against the National Council"
description: "How often do Swiss voters decide against the National Council? Every federal vote since 1875 compared, by decade and commune by commune."
pubDate: 2026-11-07
readTime: 6
category: "Datenstorys"
tags: ["Schweiz", "Abstimmungen", "Nationalrat", "Data Visualization"]
cover: "../../assets/blog/tm-swiss-communes-and-the-national-council-cover.png"
---

**Stand:** November 2026 · **Autor:** Thomas Massie · **Lesedauer:** ca. 6 Minuten

In Switzerland, before a federal proposal goes to the people, parliament takes a final vote on it. Hence, for most votes one can compare two yes shares, parliament’s and the voters’.

When following recent federal proposals I got the impression that there is quite a difference between the parliament’s take on a topic, and what people actually want. However, this could have just been my very own biased view on matters.

So I built [People vs Parliament](https://thomassie.me/projects/people-vs-parliament/) to check whether this is actually true, or not. For parliament it takes the National Council, the larger of the two chambers. The question: “How often did the people decide the other way?”

## The national picture

Up to the vote day of 27 September 2026, 26.2% of the federal votes in the 2020s went against the National Council’s majority. That is more than in any decade since the 1950s, when it was 39.0%. The figure updates with every vote day, the next on 29 November 2026. (Abstentions are not counted, and counter-proposals are left out.)

What I found only partly confirmed my impression: whether people voted more or less against the parliament depended on the municipalities one is looking at. There’s a huge gap between them.

## Reading the vote chart

The main chart is a scatter plot of every federal vote since 1875 for which the Council’s final vote is known, the Council’s yes share on the horizontal axis and the people’s on the vertical. A dot in either shaded corner, top left (Council no, people yes) or bottom right (the reverse), is a vote against the Council, drawn in red.

![Scatter plot of 634 Swiss federal votes, the National Council's yes share against the people's, with the Nursing initiative of 2021 selected](../../assets/blog/tm-swiss-communes-and-the-national-council-1.png)

*The vote chart of People vs Parliament, with the Nursing initiative of 28 November 2021 selected: 39.0% yes in the National Council, 61.0% among voters. Data: Swissvotes, Federal Statistical Office.*

The top-left corner is where a popular initiative (a proposal citizens put to the vote with signatures) lands when most voters said yes although the Council was against it. All four initiatives accepted in the 2020s are there, for example the 13th monthly old-age pension of 2024, with 35.4% yes in the Council and 58.3% among voters.

However, an initiative also needs a majority of the cantons. The Responsible Business initiative of 2020 is in that corner with 50.7% yes among voters, and still failed for lack of one.

The bottom-right corner holds proposals the Council approved and the people rejected, mostly laws and constitutional amendments put to a referendum.

A general pattern can be explained mostly by the type of vote: optional and mandatory referendums are always supported by the parliament, while initiatives rarely get a majority there. Constitutional amendments go to the vote automatically (mandatory), and a law or decree does when it is challenged with signatures (optional). Both votes are held on something parliament itself has passed, so its final vote is a yes by definition. Parliament usually recommends rejecting initiatives: the National Council’s majority said yes to only 7 of 233.

On the chart, referendum dots therefore sit right of the 50% line and initiative dots mostly left of it, so the two shaded corners hold largely different kinds of votes.

## Where communes side with the Council, and where they don’t

The commune map shows how often each commune (municipality) sided with the Council in the 92 votes from 2016 up to 27 September 2026. Pontresina (GR) did so in 93.5% of them, the highest share, and Schelten (BE) in 45.7%, the lowest.

![Map of Swiss communes shaded by their share of votes against the National Council since 2016, with Diepoldsau selected](../../assets/blog/tm-swiss-communes-and-the-national-council-2.png)

*The commune map of People vs Parliament. It shows the share of votes against the National Council since February 2016, the reverse of the share above. Selected: Diepoldsau (SG), against the Council in 23 of 92 votes (25.0%), Switzerland 20.7%.*

Many of the communes at the low end are in the Bernese Jura, the mostly French-speaking part of the canton of Bern. The four French-speaking cantons (Geneva, Vaud, Neuchâtel and Jura) also sided with the Council less often than the rest of the country when all their voters are counted together. Yet the low end includes German-speaking communes too: Schelten itself, and two in the canton of Schwyz.

At the high end are affluent communes such as Kilchberg (ZH) and Meggen (LU).

A second scatter plot uses the map’s measure turned round, the share of votes in which a commune’s majority went against the Council, and sets it next to the median taxable income per tax return (tax year 2023, estimated from income classes). The page gives a rank correlation of −0.54, which compares how the communes rank on both: communes with higher incomes tended to go against the Council less often. This is a pattern across communes, so it says nothing about why, or about any single voter.

Moreover, tax statistics leave out some residents.

## The data and their updates

The question and the rules were mine, above all to work with official data and not with personal data projects, because of transparency and maintenance. An AI agent (Claude) found the sources and read their terms, and built a cloud database (MotherDuck), the checks and the page itself. I checked the result on the page and asked for changes.

The data refresh every night, and every 15 minutes on federal vote days. If a check fails, the refresh stops and the page keeps the last good data. On vote days the page shows results while votes are counted. Its first real vote day is 29 November 2026, so a vote day was rehearsed first, by replaying 27 September 2026 with only part of the communes counted.

The page is on my site as [People vs Parliament](https://thomassie.me/projects/people-vs-parliament/), part of the [Swiss Democracy Lab](https://thomassie.me/projects/swiss-democracy-lab/), and its search box finds any commune.

If you spot a mistake, or a flaw in how the page reads the data, I would like to hear about it.

Tags: Swiss Democracy Lab, Switzerland, direct democracy, popular votes, referendums, popular initiatives, National Council, map, visualization, MotherDuck

Share [LinkedIn](https://www.linkedin.com/shareArticle?mini=true&url=https://thomassie.me/2026-11-07-swiss-communes-and-the-national-council/)

---

*Originally published at [thomassie.me/2026-11-07-swiss-communes-and-the-national-council/](https://thomassie.me/2026-11-07-swiss-communes-and-the-national-council/)*

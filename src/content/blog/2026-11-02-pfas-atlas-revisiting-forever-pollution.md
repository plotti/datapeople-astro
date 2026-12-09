---
title: "Why I updated my PFAS map"
description: "Why the 2023 PFAS map was rebuilt as PFAS Atlas: a much larger dataset, a full-screen map and profiles for each place."
pubDate: 2026-11-02
readTime: 4
category: "Datenstorys"
tags: ["PFAS", "Umwelt", "Karte", "Data Visualization"]
cover: "../../assets/blog/tm-pfas-atlas-revisiting-forever-pollution-cover.png"
---

**Stand:** November 2026 · **Autor:** Thomas Massie · **Lesedauer:** ca. 4 Minuten

Back in March 2023 I came across the Forever Pollution Project, a cross-border investigation into PFAS, the synthetic “forever chemicals”. What caught my attention was that the team had published all of their data with the reporting, which I thought was a truly smart move. It meant people like me could get at the figures, explore them, and form their own view, which is good for transparency and trust.

So I had a go myself. I built a small Shiny app (Shiny is a framework for small web apps in R) on their expert dataset, a CSV hosted by Le Monde, because I wanted to avoid downloading and processing the data before feeding it into a visualisation tool. It had a map, a side panel and a tooltip, with filters and a city search. About 150 lines of code, nothing fancy. I wrote about it in [a blog post](https://thomassie.me/2023-03-19-forever-pollution-project/) and put up [a project page](https://thomassie.me/ForeverPollutionProject/2023/) that links to the old app.

Apart from the open data, why did this topic stick with me? These chemical compounds are toxic, they do not go away quickly, and they are extremely widespread. I find that scary, and I think it needs attention from the public. It is in everyone’s interest to know about the dangers, the extent of the pollution, how people are affected, and how to stay away from these substances, if that is possible at all.

## Why it needed an update

That old app is still running, and it still shows the 2023 file. In the meantime two things changed. The dataset has grown and found a new home, and the tools for building on top of it are very different now.

On the data side, research projects started contacting the team after the original publication, because they wanted to reuse the figures. So the CNRS, the French national research centre, took the work on, and since January 2024 the data has lived in the [PFAS Data Hub](https://pdh.cnrs.fr/en/), run by CNRS Humanities & Social Sciences. The Hub went back to the raw data of each source and kept far more of it, including all of the substances and the values below the detection limit, the lowest concentration a lab can reliably measure. The manual processing steps of the original dataset were replaced by Python and SQL scripts, so every choice leaves a trace and mistakes can be corrected. My app is not affiliated with the CNRS or the Hub.

As for the tools, with an AI coding agent like Claude Code, one person can now put together something much bigger than I managed on my own three years ago. In my case, Claude Code covers the fields I am not so good at, like the web development a truly convincing app needs, and also the user experience. So I decided to revisit the app.

## What the new app does

The result is called PFAS Atlas, and it sits on a much larger dataset than the old one. It has a full-screen map, a profile for each place, filtered views that can be shared by link, and CSV and PDF exports. For drinking water, it also checks samples against the EU limit for PFAS that has applied since January 2026, and shows how many samples can be judged against it at all, which the old map could not show.

![The PFAS Atlas map of Europe with its filter panel](../../assets/blog/tm-pfas-atlas-revisiting-forever-pollution-1.png)
*The map of PFAS Atlas. Data: PFAS Data Hub, CNRS Humanities & Social Sciences.*

A bigger dataset makes it even more important to be clear about what the data cannot show. With so many points, the map looks much more complete than it really is, and it becomes easier to forget what is missing. That is why the app opens with the line: “An empty area usually means nobody tested there, not that it is clean.”

## Where to read more

The full story of how PFAS Atlas was built, and what it can and cannot say, is on the [2026 project page](https://thomassie.me/ForeverPollutionProject/2026/). An overview of both versions, the 2023 app and this one, sits on the [overview page](https://thomassie.me/ForeverPollutionProject/). You can also open [PFAS Atlas](https://thomassie.shinyapps.io/pfas-atlas/) directly.

As in 2023, if you spot a mistake, or a flaw in how it reads the data, I would genuinely like to hear about it.

Tags: Data and Business, data analytics, AI, PFAS, Shiny

Share [LinkedIn](https://www.linkedin.com/shareArticle?mini=true&url=https://thomassie.me/2026-11-02-pfas-atlas-revisiting-forever-pollution/)

---

*Originally published at [thomassie.me/2026-11-02-pfas-atlas-revisiting-forever-pollution/](https://thomassie.me/2026-11-02-pfas-atlas-revisiting-forever-pollution/)*

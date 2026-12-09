---
title: "A dashboard without a BI tool, packed into a Mac app"
description: "From report to Shiny dashboard to a Mac app: comparisons, dark mode, PDF export, and where this approach makes sense."
pubDate: 2026-10-26
readTime: 9
category: "Dashboards & Reporting"
tags: ["Dashboard", "Shiny", "R", "Mac App", "Data Visualization"]
cover: "../../assets/blog/tm-from-shiny-dashboard-to-dmg-cover.png"
---

**Stand:** October 2026 · **Autor:** Thomas Massie · **Lesedauer:** ca. 9 Minuten

This is the third of three posts about the reporting solutions I put together when applying for a position with SERV. The first two describe how the synthetic data was created and how the HTML report was built on top of it. That report is interactive, but only within the views and the reporting date I had prepared. So the next step was a dashboard, where the reader picks the year and the year to compare it with, and drills down by industry, region and country, without waiting for me to rebuild anything. The constraints stayed the same: no heavyweight BI tool such as Tableau, and something that is easy to automate, versionable and free of licence costs.

## From report to dashboard

The dashboard is built with [Shiny](https://shiny.posit.co) and runs on the same data as the report. With no filter applied, its figures match the report’s key figures exactly, and every breakdown adds up to the total. It also looks the same, because it reads a copy of the `_brand.yml` file described in the report post, so logo and colours are defined in one place for both. Ten KPI cards show the stocks and the result of the selected year, each with the change against the comparison year.

## Comparing like with like

One thing in the data shaped the whole design: the figures stop on 30 June 2026. The most natural thing to do with a dashboard is to put this year next to last year. Here, however, this would compare half a year of premiums with a full year, and almost everything would look like a slump. Each single figure would be correct, but the comparison as a whole would be misleading. So, whenever 2026 is one of the two years, the dashboard compares January to June 2026 with January to June of the comparison year. In all other cases it compares whole years. And in the small trend lines on the KPI cards, the half year is drawn as a hollow point that is not joined to the line, so that nobody reads it as a full year by mistake.

```
# Always compare like with like: if one of the two years is still open, both as first half
# (stocks at 30.06.), otherwise whole years (stocks at 31.12.)
period_for <- function(year, comparison) {
  if (!is.na(open_year) && open_year %in% c(year, comparison)) "H1" else "FY"
}
```

![Card for 2026 vs. 2025](../../assets/blog/tm-from-shiny-dashboard-to-dmg-1.png)
*First half of 2026 vs. first half of 2025.*

![Card for 2025 vs. 2023](../../assets/blog/tm-from-shiny-dashboard-to-dmg-2.png)
*2025 vs. 2023.*

Other guardrails follow the same thinking. The loss ratio is left blank below half a million francs of earned premium, because otherwise a very small country could show a ratio of six thousand per cent. The colour of a change always shows whether it is good or bad for the insurer, so a rise in claim payments is marked as bad. Moreover, every change also carries an arrow and a sign, so that colour is never the only cue (which matters for readers with a colour vision deficiency).

## One question per row

For the drill-downs I wanted each row to answer a single question, namely whether a given group is unusual or not. A bullet chart does this quite well. It shows a bar for the selected year, a circle for the comparison year, and a short vertical line for the long-run average. A click on a bar filters the whole dashboard to that group, and a second click clears the filter again.

![Bullet chart for fast comparisons](../../assets/blog/tm-from-shiny-dashboard-to-dmg-3.png)
*Bullet chart allowing for a fast comparison between selected value, comparison value, and average value.*

## Dark mode and PDF export

Two smaller features make the dashboard more pleasant to use. The first is a light and a dark mode. The dashboard starts in whatever the computer is set to, and a switch in the header changes it at any time. The charts are then redrawn with colours adjusted for the dark background, so that they stay readable. The second is a PDF button. A dashboard view is harder to pass on than a report, because the next person would have to make the same selections to see the same thing. So one click saves the current view as a one-page PDF of about 400 KB, in the same 3:2 format as the screen and with a file name that reflects the selection. The export always uses the light theme, so that the PDF also looks right when it is printed.

![Light mode](../../assets/blog/tm-from-shiny-dashboard-to-dmg-4.png)
*Light mode.*

![Dark mode, Belarus selected](../../assets/blog/tm-from-shiny-dashboard-to-dmg-5.png)
*Dark mode; filtered for Belarus.*

## One more thing: the dashboard as an app

The HTML report can simply be sent by e-mail, as described in the previous post. A Shiny dashboard cannot be shared that easily, because it needs a running R session behind it. This usually means either R installed on the reader’s machine or a server. On my own machine that is no problem, but it makes the dashboard awkward to share with anyone who does not work with R. So I packed the whole thing into a Mac app, together with its own copy of R and all 77 packages the dashboard depends on.

For this I used the R package [shinyelectron](https://cran.r-project.org/package=shinyelectron). It wraps the Shiny app in Electron, the framework many desktop apps are built on. With the setting below, it also puts a portable R into the app (in my case R 4.6.1, the same version I developed with). The whole build is a single script. The first run took a few minutes, mainly because the portable R had to be downloaded, and later rebuilds take about a minute.

```
build:
  type: "r-shiny"
  # A portable R with the app's packages ships inside the app: works offline and needs no R
  # on the recipient's Mac
  runtime_strategy: "bundled"
  # …
```

## Pros and cons

The result is a single disk image of about 290 MB. Since everything needed is inside, the app starts its own R in about four seconds and then shows exactly the same dashboard as on my machine. And quitting the app also stops R, so nothing keeps running in the background.

However, there are also some drawbacks at the moment. The file is large, because a whole R installation travels with it. I have only built it for Macs with Apple Silicon. The app is not signed, because I do not have a paid Apple developer certificate (see the note at the end). Moreover, shinyelectron itself is still young, and its author describes it as experimental and not yet meant for production use. And, as with the report, the data travels inside the file, so the same rule applies: it should only contain what one would also be willing to send by e-mail.

## Have a look yourself

Anyone with an Apple Silicon Mac is welcome to try the app. Both the report and the app can be found on [this page](https://thomassie.me/serv-reporting-showcase-public/), and the app can also be [downloaded directly](https://github.com/thomassie/serv-reporting-showcase-public/releases/latest/download/portfolio-cockpit-arm64.dmg). Please note that, like the report, the interface is in German. After opening the disk image, drag the app into the Applications folder and start it from there (for the first launch, see the note at the end).

![Installing the app](../../assets/blog/tm-from-shiny-dashboard-to-dmg-6.png)
*After double-clicking the `.dmg` file, drag the app icon into the Applications folder.*

![Launching the app](../../assets/blog/tm-from-shiny-dashboard-to-dmg-7.png)
*From there, the app opens like any other.*

[](/img/app_report_dashboard_movie.mp4)

*The dashboard is fast and super easy to use.*

## Where this approach makes sense

Of course, a single file does not replace a BI platform. Where many people work with data that changes every day, and where access rights have to be managed, a tool such as Power BI or Tableau is the better choice. However, there are quite a few situations in which a report or an app in a file is simpler and cheaper. One example is a consulting project, where the analysis is handed over to the client at the end. With a BI tool, the client’s staff would often need licences of their own, or the consultant would have to keep hosting the dashboard after the project has ended. A file, on the other hand, simply belongs to the client, opens without an account and keeps working when the project is over. The same applies to smaller companies, associations or public bodies without any BI infrastructure, and to analyses that are only needed once or a few times a year. Moreover, a report frozen at a reporting date is also a record. It can be filed with the minutes of a board meeting or put into a data room, and it will still show the same figures years later. And since nothing runs on a server, the data does not have to be uploaded to any cloud service. The limits are the ones mentioned above: whoever receives the file can see all the data inside it, and an unsigned app may well be blocked on company computers that are centrally managed.

That completes the series: [synthetic data calibrated to published figures](/blog/2026-10-01-synthetic-data-calibrated-to-published-totals/), [a report generated from code](/blog/2026-10-08-an-html-report-without-bi-tools/), and a dashboard that can be handed over as an app. None of it needed a BI tool or a licence, and all of it can be rebuilt from the code whenever the data changes, which is what I set out to show in the first place.

## A note on the first launch

Because the app is not signed, macOS refuses to open it the first time and warns that it cannot check the app for malicious software. On older versions of macOS, a right-click on the app and Open is enough to get past this. From macOS 15 (Sequoia) on, this shortcut no longer works. Instead, open System Settings → Privacy & Security, scroll down to the message about the blocked app, click “Open Anyway” and confirm with the password or Touch ID. This is only needed once, and afterwards the app starts normally.

Tags: business intelligence, data analytics, reporting, dashboards, R, Shiny, app

Share [LinkedIn](https://www.linkedin.com/shareArticle?mini=true&url=https://thomassie.me/2026-10-26-from-shiny-dashboard-to-dmg/)

---

*Originally published at [thomassie.me/2026-10-26-from-shiny-dashboard-to-dmg/](https://thomassie.me/2026-10-26-from-shiny-dashboard-to-dmg/)*

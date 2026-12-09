---
title: "The two skills needed to run an analysis with AI"
description: "Business people now run their own analyses with AI. Data literacy and AI fluency make that safe, and three signs show when to bring in a data analyst."
pubDate: 2026-11-14
readTime: 5
category: "Datenstrategie"
tags: ["Data Literacy", "AI Fluency", "AI", "Data Culture"]
cover: "../../assets/blog/tm-two-skills-for-ai-analysis-cover.png"
---

**Stand:** November 2026 · **Autor:** Thomas Massie · **Lesedauer:** ca. 5 Minuten

A year ago, a retention question would have become a ticket for the data team and come back two weeks later. Now someone on the business side can describe their tables to an AI assistant and have the breakdown within minutes. In my own work I see this more and more often, usually without the data team. The numbers that come out of it can be wrong without anybody noticing.

The usual way to answer such a question is to group subscribers by the week they joined (a so-called cohort) and to track how many are still around two months later. An AI asked for that breakdown might silently count win-back subscribers, people who cancelled and later came back, as though they had never left. As a result, the retention curve looks better than it should, and this is exactly the number headed for a budget meeting.

The code works, the chart looks tidy, and nothing on the screen shows the problem. A data analyst would probably have stopped and asked which subscribers should really count as retained. However, no data analyst was in the loop to ask.

## Two different skills

Two skills would, I think, have made this analysis safe. Data literacy, in the sense that matters for most business roles, is framing a question well and reading the answer honestly. The person in the example has the first part: they know why retention matters and what a good answer would change, even if they never spelled out which subscribers count. What they lack is the second part, the craft to look at the figure and sense that it cannot be right.

The person in the example also lacks AI fluency, which is a separate judgement. It is tempting to treat it as learning to prompt, but the part that protects a user is knowing how these systems fail, for instance by quietly picking a definition nobody asked for, and when to distrust their output. So, data literacy judges the number, while AI fluency judges what produced it.

![A two-by-two grid: data literacy increases to the right, AI fluency upwards. Lower left, grey: thin on both. Lower right, blue: strong on data, thin on AI. Upper left, yellow: thin on data, fluent with AI. Upper right, red: strong on both, the target.](../../assets/blog/tm-two-skills-for-ai-analysis-1.svg)

*Data literacy and AI fluency as two independent axes. Each corner fails in its own way, and only the upper right protects against both kinds of error.*

## Who needs how much

Does everyone who works with an AI now need a data analyst’s depth? No, and it is not what the evidence asks for either. Most workers who use AI need only a solid general grasp. Such a grasp is not enough to run a risky analysis alone and trust the result, but it should be enough to hand a question on once it has moved past one’s own depth. The difficulty is that this edge cannot be felt from the inside, because AI output sounds equally certain on either side of it.

Hence, the edge has to be set by signs visible from the outside: the number feeds a decision or a budget, a definition in it was never agreed, or the result cannot be checked against anything already known. Any one of these is the moment to get a data analyst involved.

## Why smooth output teaches so little

Both skills are built mostly by doing. They seem to be earned by working through real failures: two tables that do not match up, an intermediate result that cannot be true, the small struggles that normally force a person to work out what a cohort actually is. An AI assistant smooths these away, so the answer arrives clean and little is learned in producing it.

## Where to start

The practical response is small and rather dull. Run AI on problems whose answer can be checked, and then check it. Rebuild an AI result by hand at least once (recounting a single cohort would have exposed the win-backs above). Ask the assistant to show its working, and read that working before the conclusion. When it breaks, work out what went wrong before moving on.

The data analyst brought in on such a question has something to learn as well, namely how these models fail, because a good eye for a bad number does not cover that.

None of this means avoiding AI. The tools do lift output and quality, and they help the weakest performers most, as long as they are used inside what they do well. That the two skills keep a person inside that range is my own reasoning, which the evidence supports but does not prove. So the aim is to keep using AI and to treat every answer as a draft that still needs checking. It is easier to start with this habit before the next number goes into a budget meeting.

The full argument, with sources, lives in the [long-form article](/blog/2026-12-03-data-literacy-ai-fluency/).

Tags: Data and Business, data literacy, AI fluency, AI, self-service analytics, data analytics, business

Share [LinkedIn](https://www.linkedin.com/shareArticle?mini=true&url=https://thomassie.me/2026-11-14-two-skills-for-ai-analysis/)

---

*Originally published at [thomassie.me/2026-11-14-two-skills-for-ai-analysis/](https://thomassie.me/2026-11-14-two-skills-for-ai-analysis/)*

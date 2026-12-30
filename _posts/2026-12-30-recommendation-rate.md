---
layout: post
title: "Why Recommendation Rate Is the Holy Grail of Marketing"
description: "Scrunch now counts how often AI recommends a brand. Across our clients, AI named them in 44% of answers and recommended them in 13%. Why that gap matters."
date: 2026-12-30
last_modified_at: 2026-12-30
category: learn
content_type: Perspective
keywords: "recommendation rate, AI recommendation rate, Scrunch recommendation rate, recommendation rate vs mention rate, AI search metrics, AI visibility metrics, recommendation strength, answer engine optimization metrics"
permalink: /learn/recommendation-rate/
schema_about: https://soulcraftagency.com/learn/recommendation-rate/#term
schema_markup: '{"@context": "https://schema.org", "@graph": [{"@type": "DefinedTerm", "@id": "https://soulcraftagency.com/learn/recommendation-rate/#term", "name": "Recommendation Rate", "alternateName": ["AI recommendation rate"], "description": "The share of AI answers that recommend a brand, out of all answers to a tracked set of prompts. Introduced as a metric by Scrunch in December 2026. It counts answers that recommend the brand outright or for a particular kind of buyer, and leaves out answers that only name it.", "inDefinedTermSet": {"@type": "DefinedTermSet", "name": "Soulcraft AI search glossary", "url": "https://soulcraftagency.com/learn/"}, "url": "https://soulcraftagency.com/learn/recommendation-rate/"}, {"@type": "FAQPage", "mainEntity": [{"@type": "Question", "name": "What is recommendation rate in AI search?", "acceptedAnswer": {"@type": "Answer", "text": "Recommendation rate is the share of AI answers that recommend a brand, out of all answers to a tracked set of prompts. Scrunch introduced it as a metric in December 2026. It counts answers that recommend the brand outright or for a particular kind of buyer, and leaves out answers that only name it."}}, {"@type": "Question", "name": "How is recommendation rate different from mention rate?", "acceptedAnswer": {"@type": "Answer", "text": "Mention rate counts every answer that names the brand. Recommendation rate counts only the answers that put it forward as a choice. Every recommendation is a mention, so recommendation rate is always the lower number. Across a sample of Soulcraft clients from September 14 to December 20, 2026, mention rate averaged 44% and recommendation rate 13%."}}, {"@type": "Question", "name": "What is a good recommendation rate?", "acceptedAnswer": {"@type": "Answer", "text": "There is no universal benchmark, because the rate depends on the prompts tracked. In a sample of Soulcraft clients from September 14 to December 20, 2026, it averaged 13% across all prompts and 12% on prompts that name no brand. The useful comparisons are against your own baseline and against competitors on the same prompts."}}, {"@type": "Question", "name": "Which tools measure recommendation rate?", "acceptedAnswer": {"@type": "Answer", "text": "Scrunch reports Recommendation Rate and Recommendation Strength on all plans as of December 2026, and it is the tool Soulcraft uses. Most AI visibility tools report mentions, citations, position and sentiment. When comparing them, check whether a tool separates being recommended from being named."}}, {"@type": "Question", "name": "How do you improve recommendation rate?", "acceptedAnswer": {"@type": "Answer", "text": "Start with the answers that name the brand without recommending it, and read why the engine preferred someone else. Then make it plain, on the brand site and on the third-party sources the engines cite, who the brand is for and why. In Soulcraft client data, nine in ten recommendations were conditional on the buyer need, so clarity about fit matters more than volume."}}]}]}'
---
<style>
.rr-note { background: var(--color-paper-2); border-left: 3px solid var(--color-accent); border-radius: 0 var(--radius) var(--radius) 0; padding: 18px 22px; margin: 2em 0; font-size: 0.92em; line-height: 1.7; }
.rr-note p { margin-bottom: 0.8em; } .rr-note p:last-child { margin-bottom: 0; }
.rr-fig { margin: 2em 0; padding: 24px 24px 18px; background: var(--color-surface); border: 1px solid var(--color-rule); border-radius: var(--radius); }
.rr-fig-title { font-family: var(--font-body); font-size: 11px; font-weight: 600; letter-spacing: 1px; text-transform: uppercase; color: var(--color-muted); margin: 0 0 16px; }
.rr-row { display: grid; grid-template-columns: 190px 1fr 44px; align-items: center; gap: 12px; margin-bottom: 12px; font-family: var(--font-body); font-size: 15px; color: var(--color-body); }
.rr-track { display: block; height: 22px; background: var(--color-paper-2); border-radius: 4px; overflow: hidden; }
.rr-track i { display: block; height: 100%; background: var(--color-accent); border-radius: 4px; }
.rr-track i.rr-soft { background: var(--color-accent-line); }
.rr-num { font-family: var(--font-display); font-size: 22px; color: var(--color-ink); text-align: right; }
.rr-fig figcaption { font-family: var(--font-body); font-size: 13px; line-height: 1.6; color: var(--color-muted); margin-top: 14px; }
.rr-wrap { overflow-x: auto; margin: 2em 0; border: 1px solid var(--color-rule); border-radius: var(--radius); background: var(--color-surface); }
.rr-table { width: 100%; border-collapse: collapse; font-size: 15px; line-height: 1.45; }
.rr-table th { text-align: left; font-weight: 600; font-size: 11px; letter-spacing: 1px; text-transform: uppercase; color: var(--color-muted); padding: 12px 14px; border-bottom: 1px solid var(--color-rule-strong); }
.rr-table td { padding: 11px 14px; border-bottom: 1px solid var(--color-rule); color: var(--color-body); vertical-align: top; }
.rr-table tr:last-child td { border-bottom: none; }
.rr-table td:last-child, .rr-table th:last-child { text-align: right; white-space: nowrap; font-variant-numeric: tabular-nums; color: var(--color-ink); font-weight: 600; }
@media (max-width: 560px) { .rr-row { grid-template-columns: 1fr 40px; } .rr-row .rr-track { grid-column: 1 / -1; grid-row: 2; } }
</style>

For as long as there has been marketing, the result everyone wanted was a recommendation. A friend says "go with them." A colleague says "we use these people and I'd do it again." Nothing a brand can buy or publish works as well as that sentence, and nobody could count how often it was said.

Now we can count it. On December 15, 2026, [Scrunch added recommendation tracking](https://scrunch.com/blog/recommendations-go-from-visibility-metrics-to-business-impact/) to its AI visibility platform. The headline number is **Recommendation Rate**: how often an AI answer recommends a brand, as distinct from naming it. I've spent the two weeks since running it across Soulcraft's client work. I think it is the holy grail of marketing measurement, and this is my case for that, with our own numbers.

<div class="rr-note" markdown="1">

**Where this comes from.** Soulcraft is an SEO agency. We run Scrunch on its agency tier for client work every week, and Scrunch is a partner of ours. The reading of the metric here is mine. The client figures are our own, pulled from Scrunch on December 30, 2026, and no client is named, on purpose.

</div>

## What is Recommendation Rate?

Recommendation Rate is the share of AI answers that recommend your brand, out of every answer to the prompts you track. Scrunch's model reads the text around each mention and sorts it into one of three strengths:

- **Highly recommended:** the answer puts the brand forward outright.
- **Recommended:** the answer puts it forward for readers with a particular need.
- **Neutral:** the answer names the brand and stops there.

The first two count toward the rate. The denominator is every answer, including the ones that never name you, so your recommendation rate can never be higher than your [mention rate](/learn/how-to-measure-ai-search-visibility/). The distance between the two numbers is where the insight is: answers where the engine knew you and chose someone else, or chose no one.

Scrunch's own analysis found that close to 53% of brand mentions were not recommendations, and that about 40% of positive-sentiment mentions were not recommendations either. Its [panel research](https://scrunch.com/blog/prompt-to-purchase-pipeline-how-ai-influences-buyer-behavior/), published in June 2026, found that a recommendation does about twice the work of a mention in getting a person to search for a brand, visit its site and view its products over the following week.

## What does our client data say?

I asked the same question of our own book. The sample is the one behind the [chart on our homepage](/#client-results): a sample of Soulcraft clients, each tracked every week from September 14 to December 20, 2026, across 125,833 AI responses. Each client counts equally in every average.

<figure class="rr-fig">
<p class="rr-fig-title">Out of every 100 AI answers to the prompts we track</p>
<div class="rr-row"><span>Named the client</span><span class="rr-track"><i class="rr-soft" style="width:44%"></i></span><span class="rr-num">44</span></div>
<div class="rr-row"><span>Recommended the client</span><span class="rr-track"><i style="width:13%"></i></span><span class="rr-num">13</span></div>
<figcaption>Source: Scrunch, 125,833 AI responses for a sample of Soulcraft clients, September 14 to December 20, 2026. Each client counts equally.</figcaption>
</figure>

<div class="rr-wrap" role="region" aria-label="Recommendation rate findings across a sample of Soulcraft clients" tabindex="0">
<table class="rr-table">
<thead><tr><th>Sep 14 to Dec 20, 2026</th><th>Result</th></tr></thead>
<tbody>
<tr><td>Answers that named the client (mention rate)</td><td>44%</td></tr>
<tr><td>Answers that recommended the client (recommendation rate)</td><td>13%</td></tr>
<tr><td>Mentions that were recommendations</td><td>30%</td></tr>
<tr><td>Positive-sentiment mentions that carried no recommendation</td><td>66%</td></tr>
<tr><td>Recommendations that came with a condition</td><td>91%</td></tr>
<tr><td>Prompts that name the client: named, then recommended</td><td>99%, 22%</td></tr>
<tr><td>Prompts that name no brand: named, then recommended</td><td>30%, 12%</td></tr>
</tbody>
</table>
</div>

Four findings stood out.

### Seven in ten mentions were not recommendations

The engines named our clients in 44% of answers and recommended them in 13%. That is three recommendations for every ten mentions, a wider gap than the roughly five in ten Scrunch reports across its own data. By client, the share of mentions that were recommendations ran from under 1% to 41%.

A mention-rate report would have shown every one of those clients as visible. Mention rate tells you the engine has heard of you. Whether you got the job is a separate question, and until this month it went unmeasured.

### Positive sentiment is not preference

Two thirds of the mentions Scrunch scored as positive carried no recommendation. An engine can describe a brand warmly and still send the buyer somewhere else. Sentiment stays in our reports as a warning light for negative coverage. It has stopped being my evidence that the engines are on a client's side.

### Being asked about by name does not settle it

On prompts that name the client, the engines mentioned the client 99% of the time, as you would expect, and recommended it 22% of the time. Some of those prompts are plain factual questions where no recommendation is called for, so read that figure loosely. It still means a buyer can ask about you directly and leave without being told to choose you.

On prompts that name no brand, the engines named the client in 30% of answers and recommended it in 12%. That 12% is the number I care most about: an unprompted recommendation, made to a buyer who has not decided yet.

### Nine in ten recommendations come with a condition

Of every recommendation in the sample, 91% were the conditional kind: recommended for a reader with a particular need. Only 9% were outright. The engines' usual sentence is "this is the right one if you are this kind of buyer," far more often than "this is the best one."

This is the finding I find most useful, because it says what earns a recommendation. An engine can only match you to a buyer if it knows who you are for. A brand with a blurred identity gets listed among the options, and a brand with a sharp one gets matched. At Soulcraft we start every engagement by writing the client's identity down in a soul file, and this is the clearest data I have seen for why that step comes first.

## Why is it the holy grail?

**It measures the thing marketing was always after.** Rankings, impressions, share of voice and Net Promoter Score are all stand-ins for one question: will someone tell a buyer to choose you? NPS asks your customers whether they would recommend you. Recommendation rate counts whether the adviser a buyer consulted did. Word of mouth used to happen in private. A growing share of it now happens in a chat window, on questions we can replay every week.

**It sits at the moment of choice.** A mention is exposure and a citation is a source credit. A recommendation is the engine making part of the decision on the buyer's behalf, which is why Scrunch's panel shows it doing about double the work of a mention.

**It is earned.** No bid puts "I'd go with them" into an answer. An engine recommends on the strength of everything it has read about you: your own site, what third parties say, and how clearly all of it states who you serve. That makes the number hard to fake and worth trusting.

**It compares.** Run it on prompts that name no brand and you can see how often the engines recommend you, and how often they recommend each competitor, on the same questions. That is the closest thing to a scoreboard for AI answers I know of.

## Isn't customer lifetime value the holy grail?

It is the fair objection. I took Pete Fader's class at Wharton on modeling customer lifetime value, so I don't wave it away. CLV is counted in dollars. It covers the whole relationship, well past the first sale, and it tells you how much a customer is worth winning. If the grail is the number a business is finally run on, CLV has the better claim.

CLV has two limits that no model fixes. It arrives late: you learn what a customer was worth months or years after the marketing that won them. And it only sees the people who showed up. The buyer who asked an engine, was pointed to a competitor and never visited you appears nowhere in your customer data.

Recommendation rate measures that moment. So I hold the two together. CLV tells you what a customer is worth, and recommendation rate tells you whether you are in the running to win them. One is the result, and the other is the earliest signal of it that I know how to move. For marketing, which works on everything before the sale, that signal is the grail.

## Can you move it?

In our sample it moved, and it moved faster than mentions did. Comparing the first four weeks of the window with the last four, mention rate went from 43% to 47% and recommendation rate from 11% to 15%. Both gained about four and a half points. For mention rate that is a 10% lift. For recommendation rate it is 41%. The share of mentions that were recommendations rose from 26% to 33%.

I can't claim all of that for our work. The engines update constantly, the prompt sets for some clients changed inside the window, and fourteen weeks is a short run. What the data does show is that a brand's recommendation rate can change within a quarter.

A few cautions before this number goes on a slide:

- **It is a model's reading of a model.** Scrunch's classifier decides what counts as a recommendation. Scrunch says it has published the method and validates it against panel behavior. It is still a judgment.
- **It depends on your prompts.** Add easy questions and the rate rises while nothing in the world has changed. Fix the prompt set first, then watch the trend.
- **The engines differ.** For the clients we track on both, ChatGPT recommended them in 21% of answers and Claude in 9%, from September 14 to December 20, 2026. One blended number hides that.
- **It is not revenue.** It is the closest leading indicator I have seen. Nobody can guarantee what an engine will say, and we don't.

## How I'm using it

Three changes at Soulcraft, starting now.

1. **Recommendation rate on non-branded prompts leads every client report,** ahead of mentions, citations and sentiment.
2. **We work the gap first.** The answers that name a client without recommending it are the nearest wins. We read them, note who the engine recommended and the reason it gave, and treat that reason as the brief.
3. **We write for the condition.** If nine in ten recommendations are "right for this kind of buyer," the site and the third-party sources about a client have to say plainly who the client is for. That is [code, content and citations](/services/seo/), pointed at one outcome.

If you want to know how often the engines recommend your brand today, and who they recommend when it isn't you, [talk to us](/contact/). It is the first number we pull.

## Frequently asked questions

### What is recommendation rate in AI search?

Recommendation rate is the share of AI answers that recommend a brand, out of all answers to a tracked set of prompts. Scrunch introduced it as a metric in December 2026. It counts answers that recommend the brand outright or for a particular kind of buyer, and leaves out answers that only name it.

### How is recommendation rate different from mention rate?

Mention rate counts every answer that names the brand. Recommendation rate counts only the answers that put it forward as a choice. Every recommendation is a mention, so recommendation rate is always the lower number. Across a sample of Soulcraft clients from September 14 to December 20, 2026, mention rate averaged 44% and recommendation rate 13%.

### What is a good recommendation rate?

There is no universal benchmark, because the rate depends on the prompts tracked. In our client sample from September 14 to December 20, 2026, it averaged 13% across all prompts and 12% on prompts that name no brand. The useful comparisons are against your own baseline and against competitors on the same prompts.

### Which tools measure recommendation rate?

Scrunch reports Recommendation Rate and Recommendation Strength on all plans as of December 2026, and it is the tool we use. Most [AI visibility tools](/learn/ai-visibility-tools/) report mentions, citations, position and sentiment. When comparing them, check whether a tool separates being recommended from being named.

### How do you improve recommendation rate?

Start with the answers that name you without recommending you, and read why the engine preferred someone else. Then make it plain, on your own site and on the third-party sources the engines cite, who you are for and why. In our data nine in ten recommendations were conditional on the buyer's need, so clarity about fit matters more than volume.

## Method

All client figures come from Scrunch, for a sample of Soulcraft clients that were each tracked every week from September 14 to December 20, 2026: 125,833 AI responses in total, pulled on December 30, 2026. Each figure is calculated per client and then averaged, so every client counts equally whatever the size of its prompt set. Figures are rounded to whole percents.

Mention rate is the share of responses that name the client. Recommendation rate is the share that Scrunch labels as recommending the client, outright or for a particular need. The sentiment and condition figures cover the mentions Scrunch's model could label, about nine in ten of all mentions. The figures for prompts that name the client cover the clients that have such prompts in their set. The first-four-weeks and last-four-weeks comparison uses the weekly figures published under the [homepage chart](/#client-results). The ChatGPT and Claude comparison covers only the clients tracked on both.

## Sources

- [Go from visibility metrics to business impact with recommendation tracking and more](https://scrunch.com/blog/recommendations-go-from-visibility-metrics-to-business-impact/), Andrew Michael, Scrunch, December 15, 2026
- [The prompt-to-purchase pipeline: how AI influences buyer behavior](https://scrunch.com/blog/prompt-to-purchase-pipeline-how-ai-influences-buyer-behavior/), Dr. Michael Iannelli, Scrunch, June 17, 2026
- Scrunch platform data for a sample of Soulcraft clients, September 14 to December 20, 2026

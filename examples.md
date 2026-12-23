# Examples

Three before-and-after benchmarks, plus one in short note mode. Each shows the source text, then the output in
the format that `SKILL.md` defines. Word counts match `wc -w`. The people,
companies, and figures are made up.

1. [Messy work email](#1-messy-work-email)
2. [Wordy technical passage](#2-wordy-technical-passage)
3. [Casual blog intro](#3-casual-blog-intro)
4. [Short note mode](#4-short-note-mode)

---

## 1. Messy work email

**Prompt:** "Can you clean this up before I send it?"

### Original

Subject: Update regarding the vendor migration project

Hi team,

I am writing to let you know that the migration of the billing data was completed by Priya's team on Tuesday. Due to the fact that there was a delay with the vendor, we was not able to start testing until Thursday, which means that the launch date is going to have to be moved from March 3 to March 10.

It is important to note that each and every one of the regional leads need to conduct a review of there invoices prior to the launch. At this point in time, only two out of the five regions has done this. If your region is one of the ones that hasnt finished, please make sure to send me a confirmation by end of day Friday in order to avoid any further delays.

Also, a decision needs to be made in regards to weather we keep the old system running in parallel. I think its a really good idea, but there are costs of about $1,200 per month. Can we have a discussion about this on Monday?

Thanks in advance for you're help,
Dana

### Edited Text

Subject: Update on the vendor migration project

Hi team,

Priya's team finished migrating the billing data on Tuesday. Because of a vendor delay, we couldn't start testing until Thursday, so the launch has to move from March 3 to March 10.

Every regional lead needs to review their invoices before the launch. So far, only two of the five regions have done this. If yours hasn't finished, please send me a confirmation by end of day Friday to avoid further delays.

We also need to decide whether to keep the old system running in parallel. I think it's a great idea, but it costs about $1,200 per month. Can we discuss this on Monday?

Thanks in advance for your help,
Dana

### Edit Summary

- **Grammar:** Fixed agreement and typos. "two out of the five regions has done" -> "two of the five regions have done"; also there -> their, weather -> whether, you're -> your, hasnt -> hasn't, its -> it's.
- **Conciseness:** Cut filler openers and wordy phrases. "Due to the fact that there was a delay with the vendor" -> "Because of a vendor delay"
- **Active Voice:** Named the actor the sentence already gave. "was completed by Priya's team" -> "Priya's team finished"
- **Strong Verbs:** Turned nouns back into verbs. "conduct a review of" -> "review"; "have a discussion about" -> "discuss"
- **Word Choice:** Used one word that suits a friendly email. "a really good idea" -> "a great idea"
- **Left as is:** "about $1,200" keeps its "about", because the figure is an estimate.

### Stats

Original: 193 words | Edited: 121 words | 37% reduction

---

## 2. Wordy technical passage

**Prompt:** "Tighten this section of our design doc. Keep the Markdown intact."

### Original

````markdown
## Cache Expiration Strategy

In order to facilitate an evaluation of the performance characteristics of the caching layer, an analysis of request latency was conducted by our team across a total of 14 production services over the course of a period of 30 days. It was found that the utilization of `Cache-Control: max-age=60` resulted in a reduction in median latency of 38%, although it should be noted that there was an increase in the number of stale reads that were observed in services with write-heavy workloads, which may suggest that a time-based approach to expiration is not sufficient on its own for these particular services.

All requests were logged at the edge, and the data was then aggregated on an hourly basis. For the purposes of reproducibility, the configuration is shown below:

```yaml
cache:
  ttl_seconds: 60
  strategy: time-based  # in order to match prod
```

There are several limitations that exist with regard to this methodology, and these are described in the [appendix](https://example.com/docs/appendix).
````

### Edited Text

````markdown
## Cache Expiration Strategy

To evaluate the caching layer's performance, our team analyzed request latency across 14 production services over 30 days. Using `Cache-Control: max-age=60` reduced median latency by 38%. However, stale reads increased in services with write-heavy workloads, which may suggest that time-based expiration is not sufficient on its own for these services.

All requests were logged at the edge, and the data was then aggregated hourly. For reproducibility, the configuration is shown below:

```yaml
cache:
  ttl_seconds: 60
  strategy: time-based  # in order to match prod
```

This methodology has several limitations, which are described in the [appendix](https://example.com/docs/appendix).
````

### Edit Summary

- **Active Voice:** The source names the actor, so the sentence can lead with it. "an analysis of request latency was conducted by our team" -> "our team analyzed request latency"
- **Strong Verbs:** Replaced nominalizations. "resulted in a reduction in median latency of 38%" -> "reduced median latency by 38%"
- **Conciseness:** Cut padding. "over the course of a period of 30 days" -> "over 30 days"; "on an hourly basis" -> "hourly"
- **Readability:** Split a 61-word sentence in two and kept the contrast. "although it should be noted that there was an increase in" -> "However, stale reads increased"
- **Left as is:** "All requests were logged" stays passive, because the text does not say what logged them. "May suggest" stays, because the finding is tentative. The code block, including its comment, is unchanged.

### Stats

Original: 163 words | Edited: 99 words | 39% reduction

---

## 3. Casual blog intro

**Prompt:** "does this intro sound ok? want it to still sound like me"

### Original

So I've been baking sourdough for about three years now, and honestly? The first year was basically a total disaster. Like, each and every loaf I made came out really dense, and I just could not figure out why that was happening. I read a bunch of blogs, I watched alot of videos, and I even bought one of those super fancy Dutch ovens, and none of it made any kind of a difference whatsoever.

Then one day my neighbor took one look at my starter and she laughed. "Thats not bubbly, thats asleep," she said. The starter was being fed by me once a week. Once a week! It turns out that the thing your supposed to do, if you keep it out on the counter, is to feed it every single day.

In this post I'm going to give you an explanation of how I brought my sad little starter back to life, and what I would do differently if I was starting over from the very beginning.

### Edited Text

So I've been baking sourdough for about three years now, and honestly? The first year was basically a total disaster. Like, every loaf came out really dense, and I just could not figure out why. I read a bunch of blogs, watched a lot of videos, and even bought one of those super fancy Dutch ovens. None of it made any difference whatsoever.

Then one day my neighbor took one look at my starter and laughed. "That's not bubbly, that's asleep," she said. I was feeding it once a week. Once a week! Turns out, if you keep it out on the counter, you're supposed to feed it every single day.

In this post I'll explain how I brought my sad little starter back to life, and what I'd do differently if I were starting over.

### Edit Summary

- **Grammar:** Fixed typos and verb mood. "alot" -> "a lot"; "Thats" -> "That's"; "your supposed to" -> "you're supposed to"; "if I was starting over" -> "if I were starting over"
- **Conciseness:** Trimmed redundancy. "each and every loaf I made" -> "every loaf"; "any kind of a difference" -> "any difference"
- **Active Voice:** "The starter was being fed by me" -> "I was feeding it"
- **Strong Verbs:** "give you an explanation of" -> "explain"
- **Readability:** Split the run-on so the punchline stands alone. "and none of it made" -> "None of it made"
- **Left as is:** "honestly?", "Like,", "basically a total disaster", "Once a week!", and "every single day" are part of your voice, so they stay.

### Stats

Original: 170 words | Edited: 136 words | 20% reduction

---

## 4. Short note mode

**Prompt:** "Proofread this, short note."

### Original

In order to get ready for the audit, a review of all vendor contracts was conducted by Lena. Two of them is missing signatures, and they needs to be fixed prior to Monday.

### Output

To get ready for the audit, Lena reviewed all vendor contracts. Two of them are missing signatures and need to be fixed before Monday.

---

**Note:** Made the first sentence active ("a review of all vendor contracts was conducted by Lena" -> "Lena reviewed all vendor contracts") and fixed agreement ("is" -> "are", "needs" -> "need"). 33 -> 24 words (27% shorter).

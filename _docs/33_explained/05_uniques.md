---
title: Visits and entrances explained
menu: Visits and entrances
category: explained
permalink: /explained/visits-and-entrances
redirect_from:
  - /explained/unique-visits
  - /uniques
last_modified_at: 2026-10-25
---

At Simple Analytics, we approach things differently. Our priority is protecting your visitors' privacy while staying compliant with strict privacy laws. This means some of our statistics work differently than traditional analytics tools.

## What we actually measure

Simple Analytics doesn't count people. We don't recognize a person, so we can't count unique visitors in the traditional sense. Instead, we count **visits**. A visit starts with a pageview that comes from another website or has no referrer. We call that pageview an **entrance**.

So when you see visits in Simple Analytics, you're looking at how often people arrived on your website, not at individual people tracked across visits.

## Visits and entrances {#visitors-visits-and-sessions}

Visits and entrances are the same count, used in two places:

- **Visits** is the count for your whole website: the total, the chart, and the split per referrer, UTM code, country or device type.
- **Entrances** is that count per page: the number of visits that started on that page. The entrances of all pages add up to the visits of your website.

The pageviews that follow on your website, with your own website as referrer, belong to that visit. A visit doesn't use an identifier. We don't recognize a person across separate visits, and there is no timeout: someone who leaves a tab open for hours and then clicks a link on your website stays in the same visit. The [page-load ID](/metrics#ids) is not related to visits.

## How we detect entrances {#how-we-detect-unique-pageviews}

We use the [referrer](https://en.wikipedia.org/wiki/HTTP_referer) to determine whether a pageview starts a visit. Here's how it works:

**A pageview is an entrance when:**

- There is no referrer (direct traffic)
- The referrer's hostname is different from your website's hostname (traffic from external sources)

**A pageview is not an entrance when:**

- The referrer's hostname matches your website's hostname (internal navigation), except right after a Cloudflare challenge (see below)
- The user navigates using browser history (back/forward buttons)
- The user reloads the page
- The referrer's hostname is in your list of [unwanted referrers](/unwanted-referrers), for example a payment provider

For example, if someone visits `randomwebsite.com` and clicks a link to `yourwebsite.com`, the referrer (`randomwebsite.com`) is different from your site, so this pageview is an entrance and starts a visit.

If that same person then clicks a link to `yourwebsite.com/page`, the referrer is now `yourwebsite.com` (which matches), so this second pageview belongs to the same visit and is not an entrance.

{% include visit-steps.html from="randomwebsite.com" %}

The same logic applies to direct visits. When someone types `yourwebsite.com` directly into their browser or clicks a link that doesn't send a referrer, there's no referrer available, so this pageview is an entrance and starts a visit.

If they then navigate to `yourwebsite.com/page`, the referrer is now `yourwebsite.com`, so this second pageview is not an entrance.

{% include visit-steps.html %}

If your website uses a Cloudflare challenge (such as "I'm Under Attack" mode), visitors arrive from the challenge page on your own domain. From script version 12, we count that first pageview as an entrance and send it without a referrer, because the challenge replaced the original one.

## Why some pages have pageviews but (almost) no entrances {#why-some-pages-have-pageviews-but-almost-no-visitors}

This happens naturally with internal navigation. Once someone enters your site (an entrance on the page they land on), any other pages they open during that visit only add to pageviews, not to entrances. Only pages that people land on directly (with no referrer or a referrer from an external site) get entrances.

## Single-page applications (SPAs)

For single-page applications, we automatically count all navigation after the initial page load as not an entrance. Only the first pageview uses the referrer-based detection described above.

## No cookies or fingerprinting

> We **do not** use cookies (or any kind of storage), fingerprinting, or PII data.

Traditional analytics tools use cookies to identify unique visitors, storing them on a visitor's computer to track them over long periods. Some privacy-focused tools use hashes of IP addresses combined with dates, but this is still considered fingerprinting and requires consent under GDPR and PECR.

We don't do any of this. Our referrer-based approach requires no storage on the visitor's device and doesn't identify or track individuals.

## No consent needed

> With Simple Analytics you don't need consent. It's one of our core values.

Because we don't use cookies, fingerprinting, or any form of visitor identification, you don't need to ask for consent to use Simple Analytics. Our service is designed for companies that care about aggregate insights, not tracking individual users.

> If you have any questions about how we count visits or anything else, please [shoot us a message](https://dashboard.simpleanalytics.com/contact).

[Follow Simple Analytics](https://x.com/SimpleAnalytic) or [the founder](https://x.com/adriaandotcom) on X to see how we approach our challenges.
